# Local K8S Cluster
This repository contains the setup for a local Kubernetes cluster run within Docker through `k3d`.

## Prerequisites
* `k3d` installed
* `kubectl` installed
* Some basic Kubernetes know-how

## Creating A Cluster
To create a cluster, run `k3d cluster create -c k3d-config.yml`
> The cluster created by this project will be named `main-k3d` unless you would like to modify the config

Other basic cluster management actions:
* To stop a cluster, run `k3d cluster stop main-k3d`
* To start a cluster again, run `k3d cluster start main-k3d`
* To delete the cluster, run `k3d cluster delete -c k3d-config.yml`
* To open additional ports to `localhost`, see `k3d cluster edit main-k3d -h` for more info on the `--port-add` flag
