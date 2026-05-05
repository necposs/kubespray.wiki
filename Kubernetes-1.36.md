# Kubernetes 1.36 対応

PR: https://github.com/kubernetes-sigs/kubespray/pull/13219

## 各コンポーネントのバージョン

```
$ kubeadm config images list
registry.k8s.io/kube-apiserver:v1.36.0
registry.k8s.io/kube-controller-manager:v1.36.0
registry.k8s.io/kube-scheduler:v1.36.0
registry.k8s.io/kube-proxy:v1.36.0
registry.k8s.io/coredns/coredns:v1.14.2
registry.k8s.io/pause:3.10.2
registry.k8s.io/etcd:3.6.8-0
```

* coredns が 1.13 -> 1.14 に上がった
* pause, etcd はパッチバージョンが上がった
