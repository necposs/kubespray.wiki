# hardening テストが失敗する問題

[k8s 1.33 PR](https://github.com/kubernetes-sigs/kubespray/pull/12199) の hardning テストが失敗する
以下と同様？

https://github.com/kubernetes-sigs/kubespray/issues/11920

## 調査

とりあえず、roles/kubenretes/control-plane/tasks にある kubeadm-setup.yml をちょっと直して試してみる

"Kubeadm | Initialize first control plane node" のところ。retries を外して確認。

なおタイムアウトは kubeadm_init_timeout にあるが、これは 300s。
ubuntu20-calico-all-in-one-hardning.yml でこれをぶっこめばいいのか？