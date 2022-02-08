VPC native GKE cluster

Google Cloud Foundation Toolkit module for Kubernetes Engine.

You can also use the Network module from the toolkit for creating the VPC. The cluster should be a private, zonal cluster with private endpoints. Also make sure it’s a VPC native cluster.

You should only be able to access Kubernetes through a VM you create on the same VPC. Such a VM is called a Bastion server, a server that has controlled access which provides limited access to other resources on a network.

NOTE: Remember to terraform destroy immediately after you complete your exercise.

