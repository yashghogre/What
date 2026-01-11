Orchestrator for Docker containers. Helps in auto-scaling and deploying containers to handle services amid varying traffic.

#### Setup

Kubernetes cluster can be setup in 4 ways.
- **Kind (Kubernetes in Docker):** Good for setting up in single instance. The kubernetes cluster runs inside a Docker container.
- **Minikube:** Also good for setting up in single instance.
- **Kubeadm:** Good for setting instances where master and worker nodes are on different instances or machines. It helps in connecting multiple machines to setup a cluster.
- **EKS/AKS/GKE:** Elastic Kubernetes Service (AWS). Setup k8s cluster in AWS cloud. 

### Architecture

So, Kubernetes basically runs on clusters and workers. We have a main / master node that handles and orchestrates multiple worker nodes and these worker nodes have components like kubectl and pods that helps in running instances inside these worker nodes.

#### Master Node

The Master Node have four main components:
- **Scheduler**: This schedules tasks for worker nodes.
- **API Server**: This helps the Master Node to communicate with the worker nodes.
- **ETCD**: This is a small database inside the master node that stores data regarding the kubernetes cluster in it.
- **Controller Manager**: This continuously monitors the shared state of the cluster through the API server and make necessary changes to move the current state towards the desired state.

#### Worker Node(s)

A worker node have components:
* **kubectl**: This takes care of the container processes on a worker node.
* **Pods**: These are basically a wrapper around a container that runs a container(s) within it. We run a single container or multiple tightly coupled containers within a pod. Usually, we run a single container in a single pod.
* **Service Proxy**


#### Namespace

This is basically a workspace for managing clusters.

#### Architecture

![[Pasted image 20251102013447.png]]
This is the architecture of the kubernetes cluster. (Sorry for poor quality, taken directly from the video.) On the left is the Master Node and on the right are the worker nodes. These nodes are connected via CNI Network (Container Network Interface) 


#### Lifecycle

The lifecycle of every container follows the same path. When making a service and containerizing it, we create the docker container -> create the pod -> Deployment -> Service. Pod can be created in a namespace that acts as a group that will keep related pods inside it. We can create separate namespace for our purpose and add the pods inside it otherwise, the pods will run in default namespace. This can be done via command shell or yml files.

