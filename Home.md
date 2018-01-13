#  Kubenetes installation setup by step using Kubeadm 

The set up is done on Ubuntu VMs on Virtual box created using Vagrant. The [vagrantfile](https://github.com/anilskp/Kubenetes-setup-Kubeadm/blob/master/Vagrantfile) to create the VMs are available in the repository.

1. Create 4 VM using Vagrant up. Cluster will be created with one master and 3 worker nodes

do the following in all nodes 
*  Change to root. You may change the root password using **sudo passwd root** . 
> Swapoff -a  **to disable the swap **
* Also delete/comment the line related swap volume in **/etc/fstab**

* Install the latest Ubuntu updates and docker engine
> apt-get update

> apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

> curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -


> add-apt-repository \
>    "deb https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") \
>    $(lsb_release -cs) \
>    stable"


> apt-get update && apt-get install -y docker-ce=$(apt-cache madison docker-ce | grep 17.03 | head -1 | awk '{print }')

* Install Kubernetes 

> apt-get update && apt-get install -y apt-transport-https

> curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -


> cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
> deb http://apt.kubernetes.io/ kubernetes-xenial main
> EOF


> apt-get update
> apt-get install -y kubelet kubeadm kubectl


***
****Initialise the master
* Log in to the master node. We are goint o use Flannel as the network for our cluster. So we have to use -pod-network-cidr=10.244.0.0/16

> kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.56.101

****To start using your cluster, you need to run the following as a regular user, it is vagrant in our case. So go vagrant user do the following 

> mkdir -p $HOME/.kube
> sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
> sudo chown $(id -u):$(id -g) $HOME/.kube/config

* Download the file https://raw.githubusercontent.com/coreos/flannel/v0.9.1/Documentation/kube-flannel.yml 



> wget https://raw.githubusercontent.com/coreos/flannel/v0.9.1/Documentation/kube-flannel.yml

* edit the file and add the following "--iface=eth1" command: [ "/opt/bin/flanneld", "--ip-masq", "--kube-subnet-mgr"]
* Refer the [Link](https://github.com/kubernetes/kubeadm/issues/139) for more details. 
* This need to be done since in vagrant VMs, often eth0 is the defult first one.
* In flannel, a default bridge is selected as the first one.  The host network interface is eth1 in our case 

Edited part will be like this 

 _command: [ "/opt/bin/flanneld", "--ip-masq", "--kube-subnet-mgr", "--iface=eth1" ]

* Add static route 

> ip route add 10.96.0.0/12 dev eth1

* Now go to each worker node as root and execute 

> kubeadm join --token 82fc20.aa873208f168b3f5 192.168.56.101:6443 --discovery-token-ca-cert-hash sha256:d6311beaa1372eb1283e8923fd13398996f71e299ae6971ef4a228432ba9a6fc

**_Please make sure that you use Kube join that is displayed by your Kubeadm init command._**

* Now go to master node and verify the cluster 
>kubectl get nodes - o wide

>kubectl get pods 
