# kubernetes-autonomico


## create the kubernetes cluster
```bash
cd terraform/
terraform init
terraform plan
terraform apply
aws eks update-kubeconfig --name eks-autonomico --alias eks-autonomico
```

### Interact with k8s cluster
```bash
alias k="kubectl"
k get pods
```