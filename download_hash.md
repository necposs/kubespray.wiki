# Kubespray 標準 download_hash スクリプト
 
注意!: このスクリプトは削除された。`update-hashes` に置換されている。

scripts ディレクトリにある。

download_hash.sh がメインの模様。
download_hash.py という Python で書き直されたものもあるが、kubeadm/kubelet/kubectl しかサポートされていない

# 使用方法

Kubespray の root ディレクトリで

    $ ./scripts/download_hash.sh

とするだけ。
Githubサイトなどから自動的に最新バージョンの取得に行くので、事前にバージョン番号指定する必要はない。

checksums.yml 全体が作り直される。つまり、このファイルに記録されている全バイナリ(Kubernetes本体以外も含む)が更新される。

# download_hash.sh 分析

/roles/kubespray-defaults/defaults/main/checksums.yml を更新するスクリプト

結構長い。以下各関数の分析

## 共通

kube_version_min_required の値を取り出して kube_min_version に設定する。
(この値は /roles/kubespray-defaults/defaults/main/main.yml に定義されている)

このバージョンより下のバージョンは取得されない(後述する min_version 関数で切り捨てている)

## バージョン取得関連の関数

* get_versions
  - 各コンポーネントのバージョン番号を取得する
  - 引数は type, name, version_func
  - version_func は省略可能。省略した場合は limit_version となる
  - 今のところ type に指定できるのは github_tags だけ
  - 実際のバージョン取得は "_get_$type" 関数にデリゲートされる
* _get_github_tags
  - get_versions から呼び出される。Github のタグからバージョンを取得する関数
  - tag は https://api.github.com/repos/${name}/tags?per_page=50 から取ってくる
  - tag を取ってきたあと、version_func をパイプに通す
* version_func に指定する関数としては以下のものがある
  - limit_version
    - バージョン数を制限する関数
    - 取得するバージョン個数(デフォルトで最新7個)、バージョンのフィルタ関数(デフォルトはfilter_version)を指定する
      - filter_version は vX.Y.Z 形式のバージョンだけを通過させる
  - min_version
    - 引数に指定されたバージョン以下のバージョンを切り捨てる

## チェックサム取得関数

* get_checksums
  - 汎用関数。
  - 各アーキテクチャ (arm, arm64, amd64, ppc64le) 毎にチェックサムを取得する
  - バイナリ毎に、スキップするアーキテクチャを個別している(ここはちょっときたない)
  - チェックサム取得本体は _get_checksum で行う
* _get_checksum
  - チェックサム取得処理本体
  - バイナリ名、バージョン、アーキテクチャ、OSを引数に取る
  - Download URL をバイナリ毎に決定する
    - ここは実装が汚い。バイナリ毎の URL を全部ベタ書きしている感じ。。。うーん。
    - バイナリ本体を取ってくる場合と、sha256 ハッシュファイルのみを取ってくる場合の２通りがある
  - URL に "sha256sum" または "sha256" が含まれている場合は、そのファイルからハッシュを引き出す
    - "sha256" の場合はそのファイルを cat して第2カラムを awk で取り出すだけ
    - "sha256sum" の場合は、ファイル内に os/arch 毎に複数行が含まれる場合があるので、grep で必要な行だけ取り出す
  - そうでない場合はファイル本体を取得して sha256sum でハッシュ計算する
* 個別関数
  - 上記 get_checksums では対応できないパッケージの場合は個別関数がある
  - get_k8_checksums
    - kubeadm, kubectl, kubelet 用
    - 1.27以前は arm 用パッケージが存在しなかったので、ここだけ特別扱いしている
  - get_crictl_checksums
    - 1.29以前 arm パッケージなし
  - get_calico_crds_archive_checksums
  - get_krew_archive_checksums
  - get_containerd_archive_checksums