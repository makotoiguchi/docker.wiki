Docker is the container runtime platform. Kubernetes is the container orchestration.
Docker Swarm X Kubernetes? They are different.

> Kubernetes is written in Golang and it was based on Google's Borg written in C++

# Flow
* User inputs command to Master
* Master uses **kube-scheduler** to decide which Kubernetes Worker to deploy a new request to
* It will create a **Pod** on the Worker.
   * Pod is a group of Containers that share a pool of resources (like network namespaces, volumes, cgroups)

# Components
## Master Node

* **kube-apiserver** - exposes Kubernetes API
* **etcd** - store for all cluster data
* **kube-scheduler** - decides on which nodes the new POD will be deployed to
* **kube-controllermanager** - runs the controllers
   * node controller - node goes down?
   * application controller - maintaining the correct number of Pods
   * endpoint controller -
   * service account and token controller - create default accounts and api tokens
* **cloud-controller manager** - runs controllers that interact with a cloud provider
   * node controller - responsible for updating kubernetes nodes using cloud APIs and deleting kubernetes nodes that were deleted on your cloud
   * route controller - responsible for setting up network routes on your cloud
   * service controller - responsible for load balancers on your cloud against services of type LoadBalancer
   * volume controller - create, attach and mount volumes. Orchestrate volumes.

## Worker Node
* **kubelet**- master manages the nodes through kubelet, which is also responsible for the communication back to the master
* **kube-proxy** - runs the network proxy on each node and is responsible for managing the IPtables rules
* **container runtime** - docker, LXC, ...
* **Pod** - a group of Containers that share a pool of resources (like network namespaces, volumes, cgroups)


## Kubernetes Namespaces
Enable users to create resources with naming conventions, creating scope for names.
