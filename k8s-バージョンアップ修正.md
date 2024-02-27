1.28 に上げたときの PR はこちら https://github.com/kubernetes-sigs/kubespray/pull/10390

## バージョン確認

roles/kubespray-defaults/defaults/main/download.yml を修正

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
 
チェックサムは roles/kubespray-defaults/defaults/main/checksums.yml に記載されている

k8s アップデート時に主にチェックが必要なのは以下である。

* crictl
* crio
* kubelet
* kubectl
* kubeadm

### スクリプト

Gist -> https://gist.github.com/tmurakam/40a55679389e8638371586715f21d0f5

```
#!/bin/bash

download() {
    url=$1
    dest=$2

    if [ ! -d $dest ]; then
        mkdir $dest || exit 1
    fi

    cd $dest

    basename=$(basename $url)

    if [ -e $basename.sha256 ] && [ -e $basename ]; then
        cd ..
        return
    fi
    echo "==> download $url.sha256"
    curl -SLO $url.sha256 || {
        echo "download error"
    }
    #if [ -e $basename.sha256 ]; then
    #return
    #fi
    echo "==> download $url"
    curl -SLO $url

    cd ..
    return
}

check() {
    name=$1
    ver=$2
    urltemplate=$3

    for arch in arm arm64 amd64 ppc64le; do
        u=$(echo $urltemplate | sed "s/VERSION/$ver/g" | sed "s/ARCH/$arch/g")
        download $u $arch
    done
}

# SYSTEM: linux
# ARCH: arm, arm64, amd64, ppc64le
check crictl v1.29.0 https://github.com/kubernetes-sigs/cri-tools/releases/download/VERSION/crictl-VERSION-linux-ARCH.tar.gz
check crio v1.29.0 https://storage.googleapis.com/cri-o/artifacts/cri-o.ARCH.VERSION.tar.gz
check kubelet v1.29.0 https://dl.k8s.io/release/VERSION/bin/linux/ARCH/kubelet
check kubectl v1.29.0 https://dl.k8s.io/release/VERSION/bin/linux/ARCH/kubectl
check kubeadm v1.29.0 https://dl.k8s.io/release/VERSION/bin/linux/ARCH/kubeadm
```

