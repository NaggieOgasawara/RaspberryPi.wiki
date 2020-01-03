Welcome to the RaspberryPi wiki!

## 環境
(2019.12.19 現在)
* Ubuntu 18.04
* crosstool-ng  1.24.0
* gcc           8.3.0

## 環境作成時の問題
./configure 時にパッケージ不足で出るエラー。それぞれ不足パッケージをインストール。
* makeinfo -> texinfo
* help2man -> help2man
* libtool  -> libtool-bin
* unzip    -> unzip



## 引用ファイルの問題
### Makefileの修正
環境に合わせてディレクトリとgccのバージョン修正
### コンパイルエラー
syscalls.c 中にシンタックスエラーが含まれるが、原因不明の為、試しにコメントアウトしたら正常にコンパイルできた
/* Forward prototypes.  */の範囲全部

## uart
sudo minicom
  /dev/ttyUSB0