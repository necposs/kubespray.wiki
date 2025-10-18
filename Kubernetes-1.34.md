# Kubernetes 1.34 対応

* [Kubernetes 1.34 Support](https://github.com/kubernetes-sigs/kubespray/issues/12510)
    - [PR](https://github.com/kubernetes-sigs/kubespray/pull/12549)
* [Upgrade etcd to 3.6](https://github.com/kubernetes-sigs/kubespray/issues/12629)
    - [PR](https://github.com/kubernetes-sigs/kubespray/pull/12634)

## 各コンポーネントのバージョン

```
$ kubeadm config images list
registry.k8s.io/kube-apiserver:v1.34.0
registry.k8s.io/kube-controller-manager:v1.34.0
registry.k8s.io/kube-scheduler:v1.34.0
registry.k8s.io/kube-proxy:v1.34.0
registry.k8s.io/coredns/coredns:v1.12.1
registry.k8s.io/pause:3.10.1
registry.k8s.io/etcd:3.6.4-0
```

* etcd のバージョンが 3.5 から 3.6 に上がった
* cri-o 1.34.0 がまだ出ていない
  - https://github.com/cri-o/cri-o/milestone/30
* crictl 1.34.x は出ているので OK
* cni plugin のバージョンが現状 1.4.1 と古い。1.7.1 に上げたほうがよいか？
* calico も 3.29 で古い。3.30 に上げたほうがよさそうだが？ → 別途対応済み
  - Calieo enterprise edition の場合、[System requirements](https://docs.tigera.io/calico/3.29/getting-started/kubernetes/requirements) を見ると、3.29 はk8s 1.32 までのサポート。3.30 で 1.33 までのサポートになっているようだ。
  - OSS版は記載がないが。合わせといたほうがよさそう。
  - → 3.30 を試したが、calico-node が Ready にならない。理由は ClusterRole への権限追加が必要になっていたため
  - [#12444 Add calico v3.30 support](https://github.com/kubernetes-sigs/kubespray/issues/12444) Issue が立ってるのでそちらにまかせておく
  - → PR 送った。 Merge 完了

## 課題

* etcd が 3.6 に上がったが、ここで 'etcdctl backup' が削除されてしまった (v2 API 指定しても)。エラーが出るタスクは skip する必要がある (etcd が 3.6.0 未満の場合のみ実施)
  - [backup.yml](https://github.com/kubernetes-sigs/kubespray/blob/c03c68e8c7891414375131e480dbc6cd4ed9d440/roles/etcd/handlers/backup.yml#L33)
* cri-o を使う場合
  - cri-o を使う場合は、インベントリの `inventory/mycluster/group_vars/k8s-cluster.yml` の container_manager に crio を指定すればよい
  - ~~cri-o 1.33 の場合、install は成功するが、calico が crash して pod が ready にならない。1.34 を待たないといけなさそう？~~
    - 今やってみたら crio-o 1.33 でも動いた。たぶん VirtualBox の環境設定がミスってた。
