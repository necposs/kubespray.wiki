CI のメモ

# 基本

* Gitlab CI を使っている
* .gitlab-ci.yml が起点
  - ここから .gitlab-ci/ にある yml ファイルを include している
* ステージは以下の４つが定義されている。前の stage の job が全部完了したら次の stage にうつる
  - build: pipeline実行に必要な Docker Container を作る stage
  - test: lint とかいろいろ
  - deploy-part1
  - deploy-extended
* Job は継承関係を設定できる。'extends' で親 Job を指定する

# 基底 Job

* .job
  - 一番親？っぽい Job
  - コンテナを使う。コンテナイメージは "$CI_REGISTRY_IMAGE/pipeline:${CI_PIPELINE_ID}-${CI_COMMIT_SHORT_SHA}"
    - このイメージは build.yml の .build-container ジョブで作られる

# build フェーズ

.gitlab-ci/build.yml

* .build-container
  - コンテナをビルドする基底 job。build フェーズで実行される
  - kaniko executor でコンテナをビルドするらしい。
* pipeline-image
  - PIPELINE_IMAGE をビルドする　Job
  - Dockerfile は pipeline.Dockerfile である
    - Ubuntu jammy がベース
    - python3, docker-ce などをインストールする
    - pip で必要なパッケージをインストール
    - Vagrant をインストールする






