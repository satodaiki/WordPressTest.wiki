<br>

# WordPressのサイト構築

<br>

WordPressのサイト構築しまーーーす

手順とかWikiにまとめるお

<br>

### 動作環境について

<br>

仮想環境(CentOS)上にWordPressを置いてその上に構築しよっかなって

<br>

仮想環境の構築に使用したツール
* Vagrant、Virtual Box

Virtual BoxにのっけたOS
* CentOS7.4

CentOS7.4にインストールするパッケージ
* PHP
* Apache
* MySQL

<br>

### 環境構築の手順（大雑把）

<br>

0. CentOS7.4の準備（大事

<br>

1. 何はともあれまずはXAMP環境の構築

<br>

2. WordPressのダウンロード、インストール

<br>

3. MySQLデータベースのユーザーの作成

<br>

4. WordPressの設定ファイルの設定

<br>

5. Apache httpd バーチャルホストの設定

<br>

<b>※4 - 5は時間取る可能性あり？

<br>

### 具体的な手順について（逐次更新）

<br>

**0. CentOSのインストール**

<dir>

<br>

Vagrantのインストールは各自調べてね

CentOSはVagrantコマンドを使ってインストールしました

<dir>

`vagrant box add bento/centos-7.4`

`vagrant init bento/centos-7.4`

`vagrant up`

</dir>

インストールしたディレクトリにあるVagrantfileを編集する

<dir>

`vi Vagrantfile`

</dir>

Vagrantfileの31行目のコメントアウトを消す←じゃないとSSHで接続できない

<dir>

`config.vm.network "public_network", ip:"192.168.33.10"`

</dir>

sshでログイン

<dir>

`ssh vagrant@192.168.33.10`

</dir>

管理者権限に変更

<dir>

`sudo su -`

</dir>

とりあえずyum updateしとこうね

<dir>

`yum update`

</dir>

アップグレードもした

<dir>

`yum upgrade`

</dir>

</dir>

<br>

<br>

**1. XAMP環境の構築**

<br>

<dir>

Apacheをインストール

<dir>

`yum install httpd`

</dir>

PHPをインストール

<dir>

`yum install php`

</dir>

</dir>

<br>

**2. ワードプレスのダウンロード**

<br>

<dir>

ワードプレスをダウンロード

<dir>

`cd /var/www/html`

`wget https://ja.wordpress.org/latest-ja.tar.gz`

`tar xvzf latest-ja.tar.gz`

`rm latest-ja.tar.gz`

</dir>

ここでエラーが発生（　＾ω＾）・・・

そ、想定内なんだからねっ！（震え声）



<dir>

↓↓エラー内容↓↓

`お使いのサーバーの PHP では WordPress に必要な MySQL 拡張を利用できないようです。`

</dir>

単にPHPインストールするだけじゃ駄目なんだね

調査の結果、1.の時点でMYSQLもPHP-MYSQLもインストールしていないことが原因なことが発覚

DBはMariaDBデフォルトであるしいけるっしょとか思ってた自分を恥じました（泣）



</dir>

<br>

### 参考URL

<br>

vagrantコマンド一覧

> https://qiita.com/htano/items/0c2ebde44e3fc92b223a

WordPressインストールメモ（CentOS）| あぱーブログ

> https://blog.apar.jp/linux/5508

CentOSにWordPressをインストール - Qiita

> https://qiita.com/yyuuiikk/items/bd2b2a648b5d19002c1b

