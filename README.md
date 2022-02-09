VPC native GKE cluster

Google Cloud Foundation Toolkit module for Kubernetes Engine.

Network module from the toolkit for creating the VPC.

Inspect the cluster pods using the generated kubeconfig file:

kubectl get pods --all-namespaces --kubeconfig=kubeconfig-prod

kubectl get nodes --kubeconfig=kubeconfig-prod
