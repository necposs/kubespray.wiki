# Kubernetes 1.35 対応

## 各コンポーネントのバージョン

```
$ kubeadm config images list
registry.k8s.io/kube-apiserver:v1.35.0
registry.k8s.io/kube-controller-manager:v1.35.0
registry.k8s.io/kube-scheduler:v1.35.0
registry.k8s.io/kube-proxy:v1.35.0
registry.k8s.io/coredns/coredns:v1.13.1
registry.k8s.io/pause:3.10.1
registry.k8s.io/etcd:3.6.6-0
```

* coredns が 1.12 -> 1.13 にあがった
* etcd は 3.6系で変わらず
* pause　は変わらず
* crictl は 1.35.0 出ている
* cri-o 1.35 はまだ出てない

