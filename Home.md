### Welcome to the RaspberryPi wiki!

## env
(2019.12.19 current)
* Ubuntu 18.04
* crosstool-ng  1.24.0
* gcc           8.3.0

## problems in constructing process the environment
./configure 時にパッケージ不足で出るエラー。それぞれ不足パッケージをインストール。
* makeinfo -> texinfo
* help2man -> help2man
* libtool  -> libtool-bin
* unzip    -> unzip



## 引用ファイルの問題
### fix Makefile
環境に合わせてディレクトリとgccのバージョン修正
### compile errer
syscalls.c 中にシンタックスエラーが含まれるが、原因不明の為、試しにコメントアウトしたら正常にコンパイルできた
/* Forward prototypes.  */の範囲全部
↑
この問題はInterface2017/02のソースを使う事で根本解決したような気がする。

### frame buffer初期時の問題
MAIL_BOXの読み込み方法に問題があり、→別からソースを拾ってきて解決https://qiita.com/fireflower0/items/142d959d103769a94502

## uart
sudo minicom
  /dev/ttyUSB0