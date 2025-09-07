# Vagrant + libvirt

## Vagrant

Vagrant のインストール手順はこちら
https://developer.hashicorp.com/vagrant/install

## libvert

Ubuntu 24.04 の場合

必要なパッケージを入れておく

    $ sudo apt install libvirt-dev libvirt-daemon-system libvirt-clients qemu-kvm

ユーザを libvert group に入れておく

    $ sudo usermod -aG libvirt $USER
    $ newgrp libvirt

Vagrant に libvert plugin を入れる

    $ vagrant plugin install vagrant-libvirt

環境変数 VAGRANT_DEFAULT_PROVIDER を設定すれば、デフォルトで libvirt を使うようにできる。

    $ export VAGRANT_DEFAULT_PROVIDER="libvirt"