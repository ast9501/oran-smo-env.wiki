# Configuration
## Run playbooks to install harbor, Traefik
```
cd playbooks/
vim inventory.ini
```

* inventory.ini
```
[management]
192.168.1.78    ansible_port=22 ansible_user=ubuntu
```

* Run playbooks
```
ansible-playbook -i inventory.ini --become --become-user=root layer-1.yaml
```

## Install ArgoCD
* Install ArgoCD to Kubernetes
```
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

* Expose service as NodePort

* Get login password
```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

* Install ArgoCD CLI
```
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```
# Usage
## Connect to Harbor helm repo
### Add repo
```
# default project, library
helm repo add --ca-file ca.crt --username <user> --password <passwd> library https://harbor.winlab.nycu.org/chartrepo/library
```

### Support
* [Add self-signed certificate to trust certificate list (on windows)](https://blog.miniasp.com/post/2019/02/25/Creating-Self-signed-Certificate-using-OpenSSL)
* [crt, pem, pfx, cer, key](https://blog.csdn.net/itworld123/article/details/115553346)