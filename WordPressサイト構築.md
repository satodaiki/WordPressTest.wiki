<br>

# WordPressのサイト構築

<br>

WordPressのサイト構築だよ

自分用のまとめなので躓いたりが多いよ

参考にしないでね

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

DBはMariaDBデフォルトであるしいけるっしょとか思ってた自分を恥じました（泣）

</dir>

<br>

### ちょっと詰まった

<br>

<dir>

**つーかMariaDBがデフォルトで本当に入っているのか？**

yumのパッケージリストにはMariaDBが入っていることを確認

しかしMySQLのコマンドを打っても反応なし

これはどうゆうこと？？？

**クライアントライブラリをインストールしていないからでした**

なるほどな（　＾ω＾）・・・

</dir>

### 作業に戻るよ

<dir>

とりあえずMariaDB関係のパッケージは以下の通り

```
[root@localhost lib]# yum list | grep mariadb
mariadb-libs.x86_64                         1:5.5.56-2.el7             @anaconda
mariadb.x86_64                              1:5.5.56-2.el7             base     
mariadb-bench.x86_64                        1:5.5.56-2.el7             base     
mariadb-devel.i686                          1:5.5.56-2.el7             base     
mariadb-devel.x86_64                        1:5.5.56-2.el7             base     
mariadb-embedded.i686                       1:5.5.56-2.el7             base     
mariadb-embedded.x86_64                     1:5.5.56-2.el7             base     
mariadb-embedded-devel.i686                 1:5.5.56-2.el7             base     
mariadb-embedded-devel.x86_64               1:5.5.56-2.el7             base     
mariadb-libs.i686                           1:5.5.56-2.el7             base     
mariadb-server.x86_64                       1:5.5.56-2.el7             base     
mariadb-test.x86_64                         1:5.5.56-2.el7             base
```

クライアントライブラリ入れればすぐ動きそうなのでMariaDBで構築することを決定〜

MariaDBのパッケージリリース元のPGPキーがないとエラーを吐くようなので（参考URLを参照）、インストール

<dir>

`rpm --import https://yum.mariadb.org/RPM-GPG-KEY-MariaDB`

</dir>

リポジトリの設定を作成

<dir>

`vi /etc/yum.repos.d/mariadb.repo`

```ruby:qiita.repo
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.0.19/centos6-x86/
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
enabled=1
```

yumでクライアントライブラリをインストーール

`yum install MariaDB-client`

</dir>

### またつまづいた

<dir>

なんかyumがすげー怒ってる

```
[root@localhost lib]# yum install MariaDB-client
Loaded plugins: fastestmirror
base                                                                                                                                                                                                                   | 3.6 kB  00:00:00     
extras                                                                                                                                                                                                                 | 3.4 kB  00:00:00     
http://yum.mariadb.org/10.0.19/centos6-x86/repodata/repomd.xml: [Errno 14] HTTP Error 404 - Not Found
Trying other mirror.
To address this issue please refer to the below knowledge base article 

https://access.redhat.com/articles/1320623

If above article doesn't help to resolve this issue please create a bug on https://bugs.centos.org/



 One of the configured repositories failed (MariaDB),
 and yum doesn't have enough cached data to continue. At this point the only
 safe thing yum can do is fail. There are a few ways to work "fix" this:

     1. Contact the upstream for the repository and get them to fix the problem.

     2. Reconfigure the baseurl/etc. for the repository, to point to a working
        upstream. This is most often useful if you are using a newer
        distribution release than is supported by the repository (and the
        packages for the previous distribution release still work).

     3. Run the command with the repository temporarily disabled
            yum --disablerepo=mariadb ...

     4. Disable the repository permanently, so yum won't use it by default. Yum
        will then just ignore the repository until you permanently enable it
        again or use --enablerepo for temporary usage:

            yum-config-manager --disable mariadb
        or
            subscription-manager repos --disable=mariadb

     5. Configure the failing repository to be skipped, if it is unavailable.
        Note that yum will try to contact the repo. when it runs most commands,
        so will have to try and fail each time (and thus. yum will be be much
        slower). If it is a very temporary problem though, this is often a nice
        compromise:

            yum-config-manager --save --setopt=mariadb.skip_if_unavailable=true

failure: repodata/repomd.xml from mariadb: [Errno 256] No more mirrors to try.
http://yum.mariadb.org/10.0.19/centos6-x86/repodata/repomd.xml: [Errno 14] HTTP Error 404 - Not Found
```

調べたらなんかMariaDB.repoのbaseurlがあかんかったらしい

```
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos7-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
enabled=1
```

これでクライアントライブラリのインストール完了！！

ほんでこっからmysqlでログインしようとしてもできない（　＾ω＾）・・・

`mysql -u root -p`

↑↑このコマンドで普通ログインできるよね？ねぇ？↑↑

とりあえずサーバーライブラリをインストールしていないことが原因なのでは？と考えてサーバーライブラリをインストール

`yum install MariaDB-server`

後追いで開発ライブラリもインストール

`yum install MariaDB-devel`

もっかいログインしようとしても駄目ですねー

エラー↓

`ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/lib/mysql/mysql.sock' (2 "No such file or directory")`

これはrootユーザーが存在していないのでは？

調べたらmysqlが立ち上がってなかった（　＾ω＾）・・・

そら繋げんわってことで以下のコマンドでmysqlを起動

`/etc/init.d/mysql start`

起動完了！！

これでログインできる！！！

と思ってログインしようとしたらまたエラーが（　＾ω＾）・・・

`ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)`

deniedってことは認証エラー？？

やっぱりパスワードの設定してないのは間違ってなかったみたいだ

とりあえず以下のコマンドでmysqlを止めます

`/etc/init.d/mysql stop`

よしこれで何するんだーって思って調べたらなんか初回ログインは

`mysql`

これだけでいいっぽい、なるほどなーーって思ってもっかい起動してこのコマンド叩いたらログインできた

んでユーザーの設定もこっからするらしい

ってことでユーザーの設定

mysqlデータベースのuserテーブルがユーザー情報のあるテーブルみたいなので、とりあえずその中の情報を見ます

```
MariaDB [mysql]> use mysql
Database changed
MariaDB [mysql]> show tables;
+---------------------------+
| Tables_in_mysql           |
+---------------------------+
| column_stats              |
| columns_priv              |
| db                        |
| event                     |
| func                      |
| general_log               |
| gtid_slave_pos            |
| help_category             |
| help_keyword              |
| help_relation             |
| help_topic                |
| host                      |
| index_stats               |
| innodb_index_stats        |
| innodb_table_stats        |
| plugin                    |
| proc                      |
| procs_priv                |
| proxies_priv              |
| roles_mapping             |
| servers                   |
| slow_log                  |
| table_stats               |
| tables_priv               |
| time_zone                 |
| time_zone_leap_second     |
| time_zone_name            |
| time_zone_transition      |
| time_zone_transition_type |
| user                      |
+---------------------------+
30 rows in set (0.00 sec)

MariaDB [mysql]> select User,Password from user;
+------+----------+
| User | Password |
+------+----------+
| root |          |
| root |          |
| root |          |
| root |          |
|      |          |
|      |          |
+------+----------+
6 rows in set (0.00 sec)
```

おお、、、パスワードの設定なんもしてねぇ（　＾ω＾）・・・

ちなみに、ユーザー名一緒やんって思ったら

```
MariaDB [mysql]> select host,user,password from user;
+-----------------------+------+----------+
| host                  | user | password |
+-----------------------+------+----------+
| localhost             | root |          |
| localhost.localdomain | root |          |
| 127.0.0.1             | root |          |
| ::1                   | root |          |
| localhost             |      |          |
| localhost.localdomain |      |          |
+-----------------------+------+----------+
6 rows in set (0.00 sec)

```

それぞれホストがちがうねん

そういうわけで（どうゆうわけだ）ので、パスワードの設定しますん

あとで必要なlocalhostのユーザー以外は消すとして、今はlocalhostのrootユーザーのパスワードをUPDATE分で更新します

`UPDATE user SET Password=PASSWORD('ここに設定するパスワードを入れるよ') WHERE User='root' AND Host='localhost';`

これでおっけー！なはず！

一旦ログアウトして再度rootでログインしてみます

`mysql -u root -p`

あれ？？やっぱログインできない（　＾ω＾）・・・

調べたらセーフモードでmysqlを実行していないからっぽい？？

一旦mysqlを終了し、セーフモードで立ち上げます。

セーフモードの立ち上げコマンド↓

`mysqld_safe --skip-grant-tables`

実行結果

```
[root@localhost init.d]# mysqld_safe --skip-grant-tables
171023 16:50:21 mysqld_safe Logging to '/var/lib/mysql/localhost.localdomain.err'.
171023 16:50:21 mysqld_safe Starting mysqld daemon with databases from /var/lib/mysql
```

セーフモードで実行できてるね、うん。

で、さっきと同じようにmysqlでログインして、rootのパスワードを変更したら再起動してもっかいログインします

うん、ログインできないね

というかセーフモードで立ち上がってるのかこれは（　＾ω＾）・・・と不安になったので、さっき何も考えずに打ち込んだコマンドについて調べました↓これ

`mysqld_safe`

調べたらセーフモードで立ち上がってるわけじゃなく、このコマンド自体はmysqlサーバーを起動する度に実行されているようですね

重要なのはそのあとに付けてたオプションの方

`--skip-grant-tables`

英文をちゃんと見れば分かるけど、セーフモードで立ち上げとかじゃなく、単に権限を無視して立ち上げるために必要なコマンドらしい

そしてこのコマンドはコンフィグファイルに書き込んで実行するらしい

コンフィグファイルは/etc/my.cnfなので、これに

```
[mysqld]

skip-grant-tables
```

の文言を追加して、再起動

`systemctl restart mysqld.service`

あと、一つさっきと変えたのはpasswordを入れるカラム名

`UPDATE user SET authentication_string=password('新規パスワード') WHERE user='root';`

`password`の列を変えてたけど今回は`authentication_string`にしてみた

あとはUPDATE文の実行後に

`flush privileges;`

で変更を適用するようにした

my.cnfのskip-grant-tablesをコメントアウトして、再起動

それでもログインできなかったから、むかついてrootユーザーのパスワード列と権限列全部`password('新規パスワード')`にしてどうなるか試す

↓↓こんな感じ↓↓

```
MariaDB [mysql]> select host,user,password,authentication_string from user;
+-----------------------+------+-------------------------------------------+-------------------------------------------+
| host                  | user | password                                  | authentication_string                     |
+-----------------------+------+-------------------------------------------+-------------------------------------------+
| localhost             | root | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B |
| localhost.localdomain | root | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B |
| 127.0.0.1             | root | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B |
| ::1                   | root | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B | *81F5E21E35407D884A6CD4A731AEBFB6AF209E1B |
| localhost             |      |                                           |                                           |
| localhost.localdomain |      |                                           |                                           |
+-----------------------+------+-------------------------------------------+-------------------------------------------+
```

あとでここらへんは整理するとして、とりあえずログインできました

これだとパスワードの列を更新したおかげか権限文字列の列を更新したおかげかわからんからね

## 次行くよ

データベース接続に必要なphp-mysqlパッケージをインストールする

`yum install php-mysql`

これで接続すればいけるかと思ったけどそうでもないっぽい

とりあえず調べたら/etc/php.iniをちょっといじらなくちゃいけないっぽい

`extension=msql.so`

これがコメントアウトされていると接続できないみたいだから、コメントアウトを外す

そして再起動

`service httpd restart`

そして接続

でけたーーーー

![画像の説明](wiki/images/wordpress_initial.png)

</dir>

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

CentOS 7 に MySQL 5.7 を yum インストールして初期設定までやってみた

> http://enomotodev.hatenablog.com/entry/2016/09/01/225200

MariaDB - クライアントライブラリ

> https://mariadb.com/kb/ja/client-libraries/

インストールするRPMパッケージの検証

> https://qiita.com/kkojima0127/items/8e5956299e6b89656e82

CentOSにMariaDB最新をyumインストール

> https://qiita.com/youforce/items/d261c04ea015af8ac387

MySQLにログインしようとすると「ERROR 2002 (HY000): Can’t connect to local MySQL server through socket ‘/var/lib/mysql/mysql.sock’ (2)」というエラーが出力される

> https://blog.kujira-station.com/201508311834

Mysqlのパスワードの初期化方法

> http://appstars.jp/archive/49

MySQL 5.7でrootユーザのパスワードを再設定

> https://qiita.com/ksugawara61/items/d8d69b7d57a3afcef980