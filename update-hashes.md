# update-hashes コマンド

チェックサム取得は update-hashes コマンドで行うようになった。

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

## 502 や 504 エラーになる場合

チェックサムのファイルが最近多くなりすぎたため、たんに update-hashes を実行するとエラーになる。

更新したいエントリだけ、コマンドラインで指定すればよい。例えば

```
$ update-hashes kubeadm,kubectl,kubelet
```

である。使えるパラメータの種類は、`update-hashes -h` で確認できる。

