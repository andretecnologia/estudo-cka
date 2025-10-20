
# 🧠 CKA-LAB – Kubernetes do Zero no Windows com WSL2 + Docker + kubeadm

Este repositório documenta **todas as etapas do zero** para construir um ambiente Kubernetes local ideal para estudos do exame **CKA (Certified Kubernetes Administrator)**, utilizando:

- ✅ Ubuntu via **WSL2** no Windows  
- ✅ **Docker Desktop** como base de containers  
- ✅ **kubeadm** para criar um cluster real  
- ✅ **containerd** como runtime

Com este guia, você conseguirá montar do zero todo o ambiente, reproduzir em qualquer máquina, e praticar quase 100% do conteúdo exigido na certificação **sem gastar com EC2 ou nuvem**.

---

## 🖥️ 1. Preparação do ambiente no Windows

Antes de começar, certifique-se de:

1. Ter instalado **Ubuntu (WSL2)** pela Microsoft Store.  
2. Ter instalado **Docker Desktop** no Windows e ele estar em execução.  
3. Ter aberto o terminal do **Ubuntu (WSL2)**.

---

## 📦 2. Instalar o `kubectl`

O `kubectl` é o cliente de linha de comando para interagir com o cluster Kubernetes.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

---

## 🛠️ 3. Instalar `kind` (opcional)

O `kind` permite criar clusters Kubernetes dentro de containers Docker.  
Ele é opcional aqui, pois nosso objetivo é usar o `kubeadm`, mas pode ser útil para testes rápidos.

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x kind
sudo mv kind /usr/local/bin/
kind version
```

---

## 📥 4. Adicionar o repositório oficial do Kubernetes

Atualize o sistema e instale dependências:

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```

Crie o diretório de keyrings e importe a chave GPG do repositório Kubernetes:

```bash
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.31/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Adicione o repositório ao `apt`:

```bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.31/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Atualize e instale os componentes principais:

```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## Arquivo da aula bruto


```bash

sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/kubernetes.conf
net.ipv4.ip_forward = 1
net.ipv4.conf.all.forwarding = 1
net.ipv6.conf.all.forwarding = 1
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.conf.all.rp_filter = 0
net.ipv6.conf.all.rp_filter = 0
EOF

sudo sysctl --system

#Containerd 

apt install -y containerd

mkdir -p /etc/containerd

containerd config default>/etc/containerd/config.toml

sed -i 's/SystemdCgroup.*/SystemdCgroup = true/g' /etc/containerd/config.toml

sudo systemctl enable --now containerd
sudo systemctl status containerd

```bash

---

## 🔧 5. Ativar o `kubelet` e desabilitar `swap`

O Kubernetes exige que o swap esteja desativado.  
Além disso, habilitamos o `kubelet` para iniciar automaticamente:

```bash
sudo systemctl enable --now kubelet
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#/g' /etc/fstab
```

---

## ⚙️ 6. Configurar módulos do kernel e parâmetros de rede

Carregue os módulos necessários:

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

Configure os parâmetros exigidos pelo Kubernetes:

```bash
cat <<EOF | sudo tee /etc/sysctl.d/kubernetes.conf
net.ipv4.ip_forward = 1
net.ipv4.conf.all.forwarding = 1
net.ipv6.conf.all.forwarding = 1
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.conf.all.rp_filter = 0
net.ipv6.conf.all.rp_filter = 0
EOF

sudo sysctl --system
```

---

## 🐳 7. Instalar e configurar o `containerd` (runtime do kubelet)

```bash
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo systemctl restart containerd
sudo systemctl enable containerd
systemctl status containerd
```

---

## 🚀 8. Inicializar o cluster Kubernetes com `kubeadm`

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=$(hostname -I | awk '{print $1}')
```

---

## 📁 9. Configurar `kubectl` para o usuário atual

Após a inicialização, configure o acesso ao cluster:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes
```

---

## 🌐 10. Instalar o plugin de rede (CNI - Calico)

Para que os pods consigam se comunicar e o cluster fique com status `Ready`:

```bash
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.3/manifests/calico.yaml
kubectl get pods -n kube-system
kubectl get nodes
```

---

## 🧪 11. (Opcional) Adicionar nós workers ao cluster

No final do `kubeadm init`, será exibido um comando `kubeadm join`.  
Execute-o nos outros nós para adicioná-los ao cluster:

```bash
kubeadm join <API_SERVER_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

---

## 📊 12. Verificar o estado geral do cluster

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl cluster-info
```

---

## 🔄 13. Resetar o ambiente e começar do zero

Se quiser apagar tudo e reconstruir o ambiente do zero:

```bash
sudo kubeadm reset -f
sudo rm -rf ~/.kube
sudo systemctl restart containerd
```

---

## 📌 Observações finais

✅ Este ambiente cobre cerca de **95% do exame CKA**.  
✅ Ele foi criado **do zero** no **Ubuntu WSL2** dentro do Windows com **Docker Desktop**.  
✅ A abordagem com `kubeadm` permite praticar tarefas essenciais do exame, como:

- Criação e configuração de clusters  
- Deployments, Services, RBAC e NetworkPolicies  
- Troubleshooting de pods e componentes  
- Configuração de Storage e Volumes  
- Simulações de ambiente real de produção

💡 Para estudar **etcd backup/restore**, certificados e upgrades de cluster, considere criar mais de um nó usando VMs locais (Multipass ou VirtualBox).

---

## 🧠 Dica extra para o exame

Durante o exame CKA:

- Use `kubectl explain <recurso>` para lembrar sintaxe.  
- Use `kubectl -n kube-system get pods` e `kubectl describe` para troubleshooting.  
- Pratique `kubectl logs`, `kubectl get events` e `kubectl edit`.  
- Recrie clusters do zero com frequência para ganhar velocidade.

---

👨‍💻 Projeto: **cka-lab**  
📚 Autor: Você mesmo — prática real para dominar Kubernetes 🚀
