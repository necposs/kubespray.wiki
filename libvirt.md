# Vagrant + libvirt

## Vagrant

Vagrant のインストール手順はこちら
https://developer.hashicorp.com/vagrant/docs/installation

## libvert

Ubuntu 24.04 の場合

必要なパッケージを入れておく

    $ sudo apt install libvirt-dev libvirt-daemon-system libvirt-clients qemu-kvm

ユーザを libvert group に入れておく

    $ sudo usermod -aG libvirt $USER
    $ newgrp libvirt

Vagrant に libvert plugin を入れる

    $ vagrant plugin install vagrant-libvirt