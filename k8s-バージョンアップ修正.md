以前の PR はこちら

* 1.33: https://github.com/kubernetes-sigs/kubespray/pull/12199
* 1.28: https://github.com/kubernetes-sigs/kubespray/pull/10390

## Kubespray におけるバージョン決定の仕組み

Kubernetes バージョンは `kube_version` 変数で決定するようになっている。

`kube_version` が inventory などで明示的に指定されていない場合は、kubelet の kubelet_checksums の 'amd64' 配列の先頭に記載されているバージョンが自動的に選択される。
この配列は [checksums.yml](https://github.com/tmurakam/kubespray/blob/master/roles/kubespray_defaults/vars/main/checksums.yml) で定義されている。

## checksums.yml の更新

上述の通り、Kubernetes のマイナーバージョンを上げるには、checksums.yml に新バージョンのエントリを追加する必要がある。
checksums.yml は [roles/kubespray-defaults/defaults/main/checksums.yml](https://github.com/tmurakam/kubespray/blob/master/roles/kubespray_defaults/vars/main/checksums.yml) にある。

このファイルは、パッチバージョン更新については CI で自動更新してくれる(自動的に PR が発行される)のだが、マイナーバージョン更新についてはしてくれないので、手動で行う必要がある。

これには [scripts/component_hash_update](https://github.com/kubernetes-sigs/kubespray/tree/master/scripts/component_hash_update) を使う。

このスクリプトはパッチバージョンアップデートしか自動的にチェックしてくれないので、マイナーバージョンアップデートをチェックするなら、あらかじめマイナーバージョンのエントリをチェックサム値 '0' で checksums.yml に投入しておく必要がある。具体的には以下のコンポーネントについて追加が必要。

* crictl_checksums
* crio_archive_checksums
* kubelet_checksums
* kubectl_checksums
* kubeadm_checksums

また、etcd, cni なども別途必要になる可能性がある。

ちなみに、CI でのパッチバージョン更新機能は .github/workflows/update-patch-versions.yml に実装されている。

## バージョン確認

roles/kubespray_defaults/defaults/main/download.yml を修正

k8s バージョンに対応する各種モジュールバージョンを定義する。

具体的には以下である。また対応バージョンも調べないといけない。

* etcd
  * 対応バージョンは kubeadm で調べられる
  *   $ kubeadm config images list
* crictl
  * k8s と同じバージョンのはず
* crio
  * k8s と同じバージョンである
* snapshot_controller
  * https://kubernetes-csi.github.io/docs/snapshot-controller.html を見る
  * 最新版コンテナイメージ名変わってる。。。

## チェックサム

### 自動更新

'25/5 現在、チェックサムは Kubespray 側の CI で自動的に追加した PR が発行されるようになったので、チェックサムを手動更新する必要はない。

この機能は、 .github/workflows/update-patch-versions.yml にある。
実行時に使われるのは [scripts/component_hash_update](https://github.com/kubernetes-sigs/kubespray/tree/master/scripts/component_hash_update) である。

なお、このスクリプトはパッチバージョンアップデートしかチェックしない。マイナーバージョンアップデートをチェックするなら、あらかじめマイナーバージョンのエントリを '0' で checksums.yml に投入しておく必要がある。
 
### 手動更新

チェックサムは roles/kubespray-defaults/defaults/main/checksums.yml に記載されている

k8s アップデート時に主にチェックが必要なのは以下である。

* crictl
* crio
* kubelet
* kubectl
* kubeadm

### スクリプト

Gist -> https://gist.github.com/tmurakam/40a55679389e8638371586715f21d0f5

### Kubespray 標準スクリプト

scripts/download_hash.sh にある。
