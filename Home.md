Welcome to the RaspberryPi wiki!
(2019.12.19 現在)
### 環境
* crosstool-ng  1.24.0
* gcc           8.3.0

### 環境作成時の問題
./configure 時にパッケージ不足で出るエラー。
* makeinfo -> texinfo
* help2man -> help2man
* libtool  -> libtool-bin
* unzip    -> unzip

### uart
sudo minicom
  /dev/ttyUSB0