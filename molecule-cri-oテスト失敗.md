# 現象

Kubernetes 1.33 対応

container-engine/cri-o の molecule テストが失敗する

```
============================= test session starts ==============================
platform linux -- Python 3.10.12, pytest-8.3.5, pluggy-1.6.0
rootdir: /
plugins: testinfra-10.2.2
collected 12 items
tests/test_default.py ...........F                                       [100%]
=================================== FAILURES ===================================
_______________________ test_run_pod[ansible://ubuntu20] _______________________
host = <testinfra.host.Host ansible://ubuntu20>
    def test_run_pod(host):
        runtime = "crun"
        run_command = "/usr/local/bin/crictl run --with-pull --runtime {} /tmp/container.json /tmp/sandbox.json".format(runtime)
        with host.sudo():
            cmd = host.command(run_command)
>       assert cmd.rc == 0
E       assert 1 == 0
E        +  where 1 = CommandResult(backend=<testinfra.backend.ssh.SshBackend object at 0x70537eda9990>, exit_status=1, command=b"sudo /bin/...r: code = Unknown desc = container create failed: cannot resolve `null` under rootfs: No such file or directory\\n"\n').rc
tests/test_default.py:29: AssertionError
=========================== short test summary info ============================
FAILED tests/test_default.py::test_run_pod[ansible://ubuntu20] - assert 1 == 0
 +  where 1 = CommandResult(backend=<testinfra.backend.ssh.SshBackend object at 0x70537eda9990>, exit_status=1, command=b"sudo /bin/...r: code = Unknown desc = container create failed: cannot resolve `null` under rootfs: No such file or directory\\n"\n').rc
========================= 1 failed, 11 passed in 7.21s =========================
WARNING  An error occurred during the test sequence action: 'verify'. Cleaning up.
```

# 解析

crictl run でコンテナを実行しようとしたときにエラーになっている。
ランタイムは cri-o / crun である。

普通の cri-o でのデプロイは成功しているので意味不明 → と思ったがデプロイ失敗しとるわ

あ、cri-o デプロイテスト (almalinux9-crio.yml) みると、ランタイム crun になってなくない？いや、cri-o に crun 含まれてるか。
runc_enabled は true にしなくていいのかな？

再現手順を考えてみる:

* cri-o/crun を使うように var を設定する
* 必要な playbook を実行しておく
* 上記処理をやってみてログを見る

## 状況

journalctl -u crio で見ると以下のエラー
```
container create failed: cannot resolve `null` under rootfs: No such file or directory`
```

cri-o のバージョンによって、デプロイ成功失敗が分かれる。
1.32.4 でも NG になるのでなんか変

* 1.32.0 : OK
* 1.32.1 : OK
* 1.32.2 : OK
* 1.32.3 : OK
* 1.32.4 : NG
* 1.33.0 : NG

## 原因

以下参照
https://github.com/kubernetes-sigs/kubespray/pull/12233#issuecomment-2896934624

Slack の #crio チャンネルで。

* Ubuntu 20.04 でだけ起きるらしい
* たぶん crun level の問題?

crun の該当コード
https://github.com/containers/crun/blob/b81374d6ca9001e4843f9f8ecebbcb99939df035/src/libcrun/utils.c#L344

crun で chroot するのだが、そもそも path の値が null になってる。なんでや？