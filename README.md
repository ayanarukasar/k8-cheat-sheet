# Kubernetes (K8s) Command Cheat Sheet

## Basics

| Command | What it does |
|---|---|
| `kubectl run firstpod --image=<image>` | Creates and starts a new pod from a given container image. |
| `kubectl get pods` | Lists all pods currently running in the cluster. |
| `kubectl get pods -o wide` | Lists pods with extra info, including which node each pod is running on. |

## Describe, Explain & Watch

| Command | What it does |
|---|---|
| `kubectl explain pods` | Shows documentation/fields for the `pod` resource type. |
| `kubectl describe pod firstpod` | Shows detailed info (status, events, labels, IP) about a specific pod. |
| `kubectl get pods -w` | Watches pods in real time, showing changes as they happen. |

## Labels

| Command | What it does |
|---|---|
| `kubectl label pod firstpod env=testing` | Attaches a label (`env=testing`) to a pod. |
| `kubectl label --overwrite pod firstpod env=testing` | Updates/overwrites an existing label's value on a pod. |
| `kubectl label pod firstpod env1-` | Deletes a label (here `env1`) from a pod. |
| `kubectl label pods --all status=xyz` | Attaches a label to all pods at once. |
| `kubectl get pods --show-labels` | Lists pods along with all their labels. |

## YAML, Create & Apply

| Command | What it does |
|---|---|
| `kubectl explain pod` | Shows the schema/fields you can use inside a pod YAML file. |
| `vi firstpod.yml` | Opens/creates a YAML file to define a pod's spec. |
| `kubectl create -f firstpod.yml` | Creates a resource (pod, etc.) from a YAML file — imperative style. |
| `kubectl create -f firstpod.yml --dry-run` | Simulates creation client-side to check for errors without actually creating anything. |
| `kubectl explain pod --recursive \| less` | Shows all nested fields of the pod spec, scrollable. |
| `kubectl run secondpod --dry-run --image=<img> -o yaml` | Generates the YAML for a pod without creating it, printed to screen. |
| `kubectl run secondpod --dry-run --image=<img> -o yaml > mysecondpod.yaml` | Same as above, but saves the generated YAML to a file. |
| `kubectl edit pod myfirstpod` | Opens a live pod's config in an editor to modify it directly (imperative edit). |
| `kubectl apply -f firstpod.yml` | Creates or updates a resource to match the YAML file — declarative style. |
| `kubectl delete pods --all` | Deletes all pods in the current namespace. |

> **Imperative (`create`)** = you tell Kubernetes each exact step to take.
> **Declarative (`apply`)** = you describe the desired end state and Kubernetes figures out how to get there.

## Environment Variables & Running Commands in Pods

| Command | What it does |
|---|---|
| `kubectl apply -f firstpod.yml` | Applies a YAML that includes environment variables to the pod's containers. |
| `kubectl exec myfirstpod env` | Runs the `env` command inside a pod's (single) container to check its environment variables. |
| `kubectl exec myfirstpod -c myfirstcontainer env` | Same as above, but targets one specific container in a multi-container pod. |
| `kubectl exec myfirstpod -c <container_name> -it bash` | Opens an interactive bash shell inside a specific container — used for debugging. |

## Multi-Container Pods & Networking

| Command | What it does |
|---|---|
| `grep name <filename.yaml>` | Quickly finds container names defined inside a pod YAML file. |
| `kubectl exec myfirstpod -c firstcontainer -it bash` | Runs an interactive shell in a named container of a multi-container pod. |
| `netstat -nltp` | Lists open/listening ports inside a container. |
| `netcat -l -p 8000` | Starts listening on port 8000 (used to test container networking). |
| `telnet localhost 8000` | Connects to another container on the same pod via shared port/IP to test communication. |
| `ifconfig` | Shows network interfaces/IP — used to confirm containers in a pod share the same IP. |

## Init Containers

- An **init container** runs and must fully complete *before* the pod's main containers start. If it fails to complete, the rest of the pod won't start.

## Services

| Command | What it does |
|---|---|
| `kubectl expose pod thirdpod --port=8000 --target-port=80 --name myfirstservice` | Creates a **ClusterIP** service exposing a pod internally within the cluster. |
| `kubectl expose pod thirdpod --type=NodePort --port=8000 --target-port=80 --name myfirstservice` | Creates a **NodePort** service exposing a pod externally via a node's port. |

## ReplicationController (RC)

| Command | What it does |
|---|---|
| `vi firstrc.yml` | Creates/edits a YAML file defining a ReplicationController. |
| `kubectl explain rc --recursive \| less` | Shows all fields available for the `rc` resource. |
| `kubectl create -f firstrc.yml` | Creates the ReplicationController from its YAML file. |
| `kubectl get rc` | Lists all ReplicationControllers in the cluster. |
| `kubectl apply -f firstservice.yml` | Applies a service that load-balances traffic across the RC's pods. |
| `kubectl get pods --show-labels -w` | Watches pods and their labels live — useful to see new pods spin up after a delete. |
| `kubectl delete pod <pod_name>` | Deletes a specific pod (RC will recreate it to maintain desired replica count). |
| `kubectl get rc -w` | Watches the ReplicationController live for replica count changes. |
| `kubectl describe rc firstreplicationcontroller` | Shows detailed status/events for a specific ReplicationController. |
| `kubectl delete rc <rc_name>` | Deletes the ReplicationController without deleting its existing pods (using `--cascade=false` in real usage). |

> RC matches pods using a **selector label** — if a pod's label no longer matches, RC treats it as "missing" and creates a replacement.

## Scaling

| Command | What it does |
|---|---|
| `kubectl scale rc --replicas=5 <replica_name>` | Imperatively scales a ReplicationController up/down to 5 replicas. |
| `kubectl edit rc <rc_name>` | Opens the RC config in an editor to manually change replica count. |
| `kubectl replace -f firstrc.yml` | Replaces a resource entirely with the definition in the file. |
| `kubectl apply -f firstrc.yml` | Declaratively updates replica count (and other fields) by editing the YAML and re-applying. |

## ReplicaSet (RS)

| Command | What it does |
|---|---|
| `kubectl explain rs` | Shows the schema/fields for the ReplicaSet resource. |

- ReplicaSet is the newer, improved version of ReplicationController and supports **equality-based and set-based selectors** (RC only supports equality-based).

## Deployment

| Command | What it does |
|---|---|
| `kubectl apply -f firstdeploy.yml` | Creates/updates a Deployment (which manages ReplicaSets, which manage pods). |
| `kubectl get rs -o wide` | Lists ReplicaSets created by the Deployment, with extra details. |
| `kubectl get pods --show-labels` | Lists pods with labels to see which ReplicaSet/Deployment they belong to. |
| `kubectl rollout status deployment firstdeploy` | Shows the live rollout progress of a Deployment update. |

- Deployments handle **version updates**, **scaling up/down**, and **rollbacks** if an upgrade fails.

## Namespaces

| Command | What it does |
|---|---|
| `kubectl get ns` | Lists all namespaces in the cluster. |
| `kubectl create ns test` | Creates a new namespace called `test`. |
| `kubectl apply -f pod.yaml --namespace test` | Creates a pod inside a specific namespace. |
| `kubectl get pods --namespace test` | Lists pods within a specific namespace. |
| `kubectl get pods --all-namespaces` | Lists pods across all namespaces. |
| `kubectl config set-context --current --namespace=<namespace>` | Changes the default namespace for your current context. |

> Namespaces let different teams/projects share a cluster without naming conflicts (e.g., two teams both naming a Deployment the same thing).

---

### Quick Concept Recap
- **Pod** → smallest deployable unit; one or more containers sharing the same IP and port space.
- **ReplicationController / ReplicaSet** → ensures a desired number of pod replicas are always running.
- **Deployment** → manages ReplicaSets; adds versioning, rolling updates, and rollback.
- **Service** → gives pods a stable network endpoint (ClusterIP = internal, NodePort = external).
- **Namespace** → logical partition of a cluster to separate teams/projects.
