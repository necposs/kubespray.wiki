CI のメモ

# 基本

* Gitlab CI を使っている
* .gitlab-ci.yml が起点
  - ここから .gitlab-ci/ にある yml ファイルを include している
* ステージは以下の４つが定義されている。前の stage の job が全部完了したら次の stage にうつる
  - build
  - test
  - deploy-part1
  - deploy-extended

