# Setup kubernetes cluster
Kubernetes v1.21.6 was tested as a compatible version to run operator.

## Setup kubernetes cluster using kubespray
[kubespray v2.17.1](https://github.com/kubernetes-sigs/kubespray/tree/v2.17.1)
```
git clone https://github.com/kubernetes-sigs/kubespray.git -b v2.17.1

# Install virtualenv to setup env
sudo pip3 install virtaulenv
virtualenv kubespray-venv
source kubespray-venv/bin/activate

# (In virtualenv) Install requirements.txt
cd kubespray/
sudo pip3 install -r requirements.txt
cp -rfp inventory/sample inventory/mycluster

# Edit configs
vim inventory/mycluster/inventory.ini
vim inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml

# Run playbook
ansible-playbook -i inventory/mycluster/inventory.ini  --become --become-user=root cluster.yml -kK
```

* inventory.ini
  * replace `free5gc-dev` to your node name
```
# ## Configure 'ip' variable to bind kubernetes services on a
# ## different ip than the default iface
# ## We should set etcd_member_name for etcd cluster. The node that is not a etcd member do not need to set the value, or can set the empty string value.
[all]
free5gc-dev ansible_host=192.168.0.159 ansible_user=alan  # ip=10.3.0.1 etcd_member_name=etcd1
# node2 ansible_host=95.54.0.13  # ip=10.3.0.2 etcd_member_name=etcd2
# node3 ansible_host=95.54.0.14  # ip=10.3.0.3 etcd_member_name=etcd3
# node4 ansible_host=95.54.0.15  # ip=10.3.0.4 etcd_member_name=etcd4
# node5 ansible_host=95.54.0.16  # ip=10.3.0.5 etcd_member_name=etcd5
# node6 ansible_host=95.54.0.17  # ip=10.3.0.6 etcd_member_name=etcd6

# ## configure a bastion host if your nodes are not directly reachable
# [bastion]
# bastion ansible_host=x.x.x.x ansible_user=some_user

[kube_control_plane]
free5gc-dev
# node2
# node3

# node5
# node6

...
```

* k8s-cluster.yml
  * edit `kube_pods_subnet`: 192.168.0.0/16
  * edit `kube_network_plugin_multus`: false -> ture
```
...

## Change this to use another Kubernetes version, e.g. a current beta release
kube_version: v1.21.6

...

# Choose network plugin (cilium, calico, weave or flannel. Use cni for generic cni plugin)
# Can also be set to 'cloud', which lets the cloud provider setup appropriate routing
kube_network_plugin: calico

...

# internal network. When used, it will assign IP
# addresses from this range to individual pods.
# This network must be unused in your network infrastructure!
kube_pods_subnet: 192.168.0.0/16 #10.233.64.0/18

...

# Setting multi_networking to true will install Multus: https://github.com/intel/multus-cni
kube_network_plugin_multus: true

```