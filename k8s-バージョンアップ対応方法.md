以前の PR はこちら

* 1.36: https://github.com/kubernetes-sigs/kubespray/pull/13219
* 1.35: https://github.com/kubernetes-sigs/kubespray/pull/12812 (by mzaian)
* etcd 3.6 for k8s 1.34: https://github.com/kubernetes-sigs/kubespray/pull/12634
* 1.34: https://github.com/kubernetes-sigs/kubespray/pull/12549
* 1.33: https://github.com/kubernetes-sigs/kubespray/pull/12199
* 1.28: https://github.com/kubernetes-sigs/kubespray/pull/10390

## Kubespray におけるバージョン決定の仕組み

Kubernetes バージョンは `kube_version` 変数で決定するようになっている。

`kube_version` が inventory などで明示的に指定されていない場合は、kubelet の kubelet_checksums の 'amd64' 配列の先頭に記載されているバージョンが自動的に選択される。
この配列は [checksums.yml](https://github.com/tmurakam/kubespray/blob/master/roles/kubespray_defaults/vars/main/checksums.yml) で定義されている。

## 手順1) 各種モジュールのバージョン確認

k8s バージョンに対応する各種モジュールバージョンを調べておく必要がある。

* etcd, coredns, pause
  * 対応バージョンは kubeadm で調べられる。事前に kubeadm 最新版をインストールしておくこと。kubeadm インストール手順は[ここ](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
  *   $ kubeadm config images list
* crictl
  * k8s と同じマイナバージョンである。Github で確認する。
* crio
  * k8s と同じマイナバージョンである。Github で確認する。
* snapshot_controller
  * https://kubernetes-csi.github.io/docs/snapshot-controller.html を見る
  * 最新版コンテナイメージ名変わってる。。。
* CNI plugin
  * https://github.com/containernetworking/plugins/releases

## 手順2) checksums.yml の更新

上述の通り、Kubernetes のマイナーバージョンを上げるには、checksums.yml に新バージョンのエントリを追加する必要がある。
checksums.yml は [roles/kubespray_defaults/vars/main/checksums.yml](https://github.com/tmurakam/kubespray/blob/master/roles/kubespray_defaults/vars/main/checksums.yml) にある。
本ファイルには、各種コンポーネントのバージョンとそのバイナリの sha256 ハッシュが記載されている。

このファイルは、パッチバージョン更新については CI で自動更新してくれる(自動的に PR が発行される)のだが、マイナーバージョン更新についてはしてくれないので、手動で更新をかける必要がある。

更新には [scripts/component_hash_update](https://github.com/kubernetes-sigs/kubespray/tree/master/scripts/component_hash_update) を使う。このスクリプトは、各種コンポーネントの sha256 ハッシュを自動的に Internet から取得して YAML ファイルを更新してくれる。

ただし、このスクリプトはパッチバージョンアップデートしか自動的にチェックしてくれないので、マイナーバージョンアップデートをチェックするなら、あらかじめマイナーバージョンのエントリをチェックサム値 '0' で checksums.yml に投入しておき、それから実行する必要がある。具体的には以下のコンポーネントについて追加が必要。

* crictl_checksums
* crio_archive_checksums
* kubelet_checksums
* kubectl_checksums
* kubeadm_checksums
* etcd_binary_checksums

なお、Kubespray は最新3マイナバージョンサポートポリシーなので、Kubernetes の3マイナバージョン前のエントリは手動で削除する必要がある。

また、cni なども別途必要になる可能性がある。
なお、kubelet, kubectl, kubeadm については単に kubernetes のバージョンに合わせるだけだが、その他のコンポーネントについては上述した手順で調べておくこと。

ちなみに、CI でのパッチバージョン更新機能は .github/workflows/update-patch-versions.yml に実装されている。

## component_hash_update の使い方

Python3 が必要。`pip install scripts/component_hash_update` を実行してインストールする。
([[環境準備]]の venv 設定は事前に行っておくこと)

環境変数 API_KEY に Github token を入れておく必要がある。
token は [ここ](https://github.com/settings/personal-access-tokens) (Github の Settings -> Developer Settings (一番下)) で作る。

あとは以下のように Kubespray の root ディレクトリで、単に `update-hashes` コマンドを実行すれば checksums.yml ファイルが更新される。
```
$ export API_KEY={Github token}
$ cd {kubespray の root ディレクトリ}
$ update-hashes
```

なお、update-hashes を実行した場合、Kubernetes とは直接関係ない他の hash の update も入ってくることが多い。
これらは別の PR で対処するべきなので、削除すること

最近になって、単に update-hashes を実行すると 50x エラーになってしまうようになった。これは対象となるコンポーネント数が多すぎるため。
引数でアップデートするコンポーネントを指定しなければならい。例えば、

```
$ update-hashes crictl kubeadm kubectl kubelet
```

## 手順3) Supported versions の修正

yaml ファイルを一部手動で修正する必要がある。

具体的には、以下について新しくエントリを追加する必要がある。3バージョンサポートポリシーのため、ここから外れるバージョンは削除すること。

* roles/kubespray_defaults/defaults/main/download.yml
  - coredns_supported_versions
  - snapshot_controller_supported_versions
* roles/kubespray_defaults/vars/main/main.yml
  - pod_infra_supported_versions (pause イメージのバージョン)
  - etcd_supported_versions

## 手順4) pre-commit チェック

pre-commit を使って事前チェックとファイル修正 (README など)を行う。

```
pre-commit run -a
```

を実行してチェック・修正を行う。現状、チェックが一部失敗する (ansible-lint あたり)が、これは気にしなくてよい。
README.md や Dockerfile などの修正が入るので、これも commit する。

pre-commit の詳細は 詳細は [CONTRIBUTING.md](https://github.com/kubernetes-sigs/kubespray/blob/master/CONTRIBUTING.md)



