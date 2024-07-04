# References

* Kubeadm config reference
  - godoc: https://pkg.go.dev/k8s.io/kubernetes/cmd/kubeadm/app/apis/kubeadm

# Issue 11350: k8s 1.29 -> 1.30 issues

https://github.com/kubernetes-sigs/kubespray/issues/11350

以下のオプションが --config と同居できなくなったので対策が必要

* allow-experimental-upgrades
  - [UpgradePlanConfiguration](https://pkg.go.dev/k8s.io/kubernetes/cmd/kubeadm/app/apis/kubeadm#UpgradePlanConfiguration) の AllowExperimentalUpgrades にある
* certificate-renewal 
  - [UpgradeNodeConfiguration](https://pkg.go.dev/k8s.io/kubernetes/cmd/kubeadm/app/apis/kubeadm#UpgradeNodeConfiguration) の CertificateRenewal にある
* etcd-upgrade 
  - [UpgradeNodeConfiguration](https://pkg.go.dev/k8s.io/kubernetes/cmd/kubeadm/app/apis/kubeadm#UpgradeNodeConfiguration) の EtcdUpgrade にある
* force 
  - [UpgradeApplyConfiguration](https://pkg.go.dev/k8s.io/kubernetes/cmd/kubeadm/app/apis/kubeadm#UpgradeApplyConfiguration) の ForceUpgrade かな？
* yes
