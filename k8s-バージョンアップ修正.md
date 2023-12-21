## バージョン確認

kubeadm config images list

## チェックサム
 
チェックサムは roles/kubespray-defaults/defaults/main/checksums.yml に記載されている

k8s アップデート時に主にチェックが必要なのは以下である。

* crictl
* crio
* kubelet
* kubectl
* kubeadm



