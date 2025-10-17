# Issue

https://github.com/kubernetes-sigs/kubespray/issues/12629

# netchecker エラー

Kubernetes 1.34 対応で etcd を 3.5 -> 3.6 に上げたところ、netchecker でエラーとなる

## エラーログ

etcd cluster に接続できていない。

```
vagrant@node1:~$ kubectl logs netchecker-server-5f8579fdc7-9w4r2
Defaulted container "netchecker-server" out of: netchecker-server, etcd
I0911 09:29:21.484800       1 server.go:48] K8s netchecker. Compiled at: 20180102-12:47:46-UTC
I0911 09:29:21.484875       1 server.go:54] Start listening on 0.0.0.0:8081
I0911 09:29:21.484881       1 storer_etcd.go:55] Endpoints 'http://127.0.0.1:2379' will be used to connect to etcd.
E0911 09:29:21.485387       1 server.go:58] Error while setting up the handler. Details: Etcd ping failed: client: etcd cluster is unavailable or misconfigured; error #0: dial tcp 127.0.0.1:2379: getsockopt: connection refused
panic: Etcd ping failed: client: etcd cluster is unavailable or misconfigured; error #0: dial tcp 127.0.0.1:2379: getsockopt: connection refused


goroutine 1 [running]:
main.main()
	/home/travis/gopath/src/github.com/Mirantis/k8s-netchecker-server/cmd/server.go:59 +0x6d3
```

## 原因

netchecker-server の Pod 内で起動している etcd に --enable-v2 オプションがついていたのが原因。
etcd 3.6 でこのオプションが削除されてしまった。

このオプションを削除すれば etcd は起動するが、netchecker 側が etcd v3 API に対応してないので駄目。

一旦、netchecker で使用する etcd のバージョンを 3.5 に落とすのが早い。
そもそも netchecker 自体が長らく更新止まっているので、別のものに差し替えが必要と思われる。

## その他の課題

[[k8s 1.34 upgrade test失敗]] を参照


