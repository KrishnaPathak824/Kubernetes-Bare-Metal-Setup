### 1. Prepare Single master node and minimum 1 worker node k8s cluster using kubeadm in VMs

**_Answer:_**

- First installed vagrant and its utilities on my local machine.

- Installed the vagrant-vmware-desktop plugin to enable VMware support.

```bash
vagrant plugin install vagrant-vmware-desktop
```

- Created a Vagrantfile to define the VM configuration for the Kubernetes cluster.

- The Vagrant file used the `generic-x64/centos9s` box as the base image for the VMs.

- Configured the master node with 4GB of memory and 4 CPUs and the two worker nodes with 2GB of memory and 2 CPUs each.

- The ip addresses for the master and worker nodes were set according to the vmware network configuration using the subnets of the vmnet8 network.

```vagrantfile
Vagrant.configure("2") do |config|
  config.vm.box = "generic-x64/centos9s"
  config.vm.box_version = "4.3.12"
end

VAGRANTFILE_API_VERSION = "2"

MASTER_NODES = {
  "master" => "192.168.213.50"
}

WORKER_NODES = {
  "worker1" => "192.168.213.54",
  "worker2" => "192.168.213.55"
}

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
  config.vm.box = "generic-x64/centos9s"

  # Master node(s)
  MASTER_NODES.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip

      node.vm.provider "vmware_workstation" do |vb|
        vb.memory = 4096
        vb.cpus = 4
      end
      end

  end

  # Worker nodes
  WORKER_NODES.each do |name, ip|
    config.vm.define name do |node|
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip

      node.vm.provider "vmware_workstation" do |vb|
        vb.memory = 2048
        vb.cpus = 2
      end

    end
  end
end
```

- `vagrant up` command was used to start the VMs.

![alt text](image.png)

- `vagrant ssh master` command was used to SSH into the master node.

![alt text](image-1.png)

- First disabled the selinux on the master node.

```bash
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
```

![alt text](image-5.png)

- Disabled the swap as it is not supported by kubeadm.

```bash
swapoff -a
sed -i.bak '/ swap /s/^/#/' /etc/fstab
```

- The kernel modules were loaded and it was persisted across reboots.

```bash
# Load kernel modules
modprobe overlay
modprobe br_netfilter

# Persist kernel module loading
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
```

- The sysctl parameters were set to enable Kubernetes networking.
- The sysctl parameters were saved in a configuration file to ensure they are applied at boot time.

```bash
# Set sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply sysctl params
sysctl --system
```

![alt text](image-2.png)

![alt text](image-3.png)

- The firewall was disabled so that it does not block any Kubernetes traffic.

```bash
# Disable firewalld
sudo systemctl disable --now firewalld
```

![alt text](image-4.png)

---

### 2. Runtime containerd.

**_Answer:_**

- Installed the containerd runtime.

```bash
# Install containerd
sudo dnf -y install dnf-plugins-core
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y containerd.io
```

![alt text](image-6.png)

![alt text](image-7.png)

![alt text](image-8.png)

- Configured containerd to use systemd cgroup driver so that it is compatible with Kubernetes. It was done by creating a configuration file and enabling the containerd service. Then the containerd service was enabled and started.

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl enable --now containerd
```

![alt text](image-9.png)

- The kubernetes repository was added to the system so that kubeadm, kubelet, and kubectl can be installed.

```bash
# Add Kubernetes repo
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF

# Install Kubernetes tools
sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```

![alt text](image-10.png)

![alt text](image-11.png)

```bash
kubeadm init --pod-network-cidr=10.1.0.0/16
```

- The `kubeadm init` command was run to initialize the Kubernetes cluster. The pod network CIDR was set to `10.1.0.0/16` which means that the pods will be assigned IP addresses from this range.

![alt text](image-12.png)

- The output of the `kubeadm init` command provided instructions to set up the kubeconfig file for the master node and to join worker nodes to the cluster.

![alt text](image-13.png)

- The kubeconfig file path was set to `/etc/kubernetes/admin.conf` and the `KUBECONFIG` environment variable was set to this path so that kubectl can access the cluster due to issue on cilium installation.

```bash
export KUBECONFIG=/etc/kubernetes/admin.conf
echo "export KUBECONFIG=/etc/kubernetes/admin.conf" >> ~/.bashrc
source ~/.bashrc
```

- The `etc/kubernetes/admin.conf` file was copied to the windows host machine .kube/config file so that kubectl can be used from the host machine.

![alt text](image-16.png)

### 3. Use Cilium as CNI with overlay network.

**_Answer:_**

- The cilium CLI was installed to manage Cilium as the CNI for the Kubernetes cluster. The Cilium CLI is used to install and manage Cilium in the cluster.

```bash
# Install Cilium CLI
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```

![alt text](image-14.png)

- The cilium was installed using `cilium install` command

```bash
cilium install
```

4. Document steps taken to create the cluster from scratch using kubeadm and installing all cluster and node components.

**_Answer:_**

- The steps are documented from the above but later i used scripts to automate the process of setting up the Kubernetes cluster in kubeadm and installing Cilium as the CNI.

- For master node:

```bash
#!/bin/bash

# Disable SELinux
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# Disable swap
swapoff -a
sed -i.bak '/ swap /s/^/#/' /etc/fstab

# Load kernel modules
modprobe overlay
modprobe br_netfilter

# Persist kernel module loading
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Set sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply sysctl params
sysctl --system

# Disable firewalld
sudo systemctl disable --now firewalld

# Install containerd
sudo dnf -y install dnf-plugins-core
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y containerd.io

# Configure containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl enable --now containerd

# Add Kubernetes repo
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF

# Install Kubernetes tools
sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet

# Initialize Kubernetes (only on master/control-plane node)
kubeadm init --pod-network-cidr=10.1.0.0/16

#fix cilium
export KUBECONFIG=/etc/kubernetes/admin.conf

# Install Cilium CLI
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}

# Install Cilium CNI
cilium install
```

- For worker nodes:

```bash
#!/bin/bash

# Disable SELinux
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config

# Disable swap
swapoff -a
sed -i.bak '/ swap /s/^/#/' /etc/fstab

# Load kernel modules
modprobe overlay
modprobe br_netfilter

# Persist kernel module loading
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

# Set sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply sysctl params
sysctl --system

# Disable firewalld
sudo systemctl disable --now firewalld

# Install containerd
sudo dnf -y install dnf-plugins-core
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install -y containerd.io

# Configure containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl enable --now containerd

# Add Kubernetes repo
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.32/rpm/repodata/repomd.xml.key
exclude=kubelet kubeadm kubectl cri-tools kubernetes-cni
EOF

# Install Kubernetes tools
sudo yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes
sudo systemctl enable --now kubelet
```

![alt text](image-15.png)

- We dont need `kubeadm init` on worker nodes but use the join command to join the worker nodes to the cluster.

![alt text](image-17.png)

![alt text](image-18.png)

- The nodes status can be checked using the `kubectl get nodes` command.

![alt text](image-19.png)

![alt text](image-20.png)

5. Deploy a sample nginx pod in the cluster to test it’s working!!

**_Answer:_**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
```

- The nginx pod was deployed using the above YAML file,

```bash
kubectl get pods nginx-pod -o wide
```

- The pod was running successfully and the status was `Running` and was using the worker node `worker1`.

![alt text](image-21.png)
