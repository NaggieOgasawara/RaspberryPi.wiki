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

  1 .config - crosstool-NG  Configuration
  2  ───────────────────────────────────────────────────────────────────────────────────────────────────────
  3   ┌────────────────────────────────── crosstool-NG  Configuration ───────────────────────────────────┐
  4   │  Arrow keys navigate the menu.  <Enter> selects submenus ---> (or empty submenus ----).          │
  5   │  Highlighted letters are hotkeys.  Pressing <Y> includes, <N> excludes, <M> modularizes          │
  6   │  features.  Press <Esc><Esc> to exit, <?> for Help, </> for Search.  Legend: [*] built-in  [ ]   │
  7   │  excluded  <M> module  < > module capable                                                        │
  8   │ ┌──────────────────────────────────────────────────────────────────────────────────────────────┐ │
  9   │ │                Paths and misc options  --->                                                  │ │
 10   │ │                Target options  --->                                                          │ │
 11   │ │                Toolchain options  --->                                                       │ │
 12   │ │                Operating System  --->                                                        │ │
 13   │ │                Binary utilities  --->                                                        │ │
 14   │ │                C-library  --->                                                               │ │
 15   │ │                C compiler  --->                                                              │ │
 16   │ │                Debug facilities  --->                                                        │ │
 17   │ │                Companion libraries  --->                                                     │ │
 18   │ │                Companion tools  --->                                                         │ │
 19   │ │                                                                                              │ │
 20   │ └──────────────────────────────────────────────────────────────────────────────────────────────┘ │
 21   ├──────────────────────────────────────────────────────────────────────────────────────────────────┤
 22   │                     <Select>    < Exit >    < Help >    < Save >    < Load >                     │
 23   └──────────────────────────────────────────────────────────────────────────────────────────────────┘
 24 
 25 .config - crosstool-NG  Configuration
 26  → Paths and misc options ──────────────────────────────────────────────────────────────────────────────
 27   ┌───────────────────────────────────── Paths and misc options ─────────────────────────────────────┐
 28   │  Arrow keys navigate the menu.  <Enter> selects submenus ---> (or empty submenus ----).          │
 29   │  Highlighted letters are hotkeys.  Pressing <Y> includes, <N> excludes, <M> modularizes          │
 30   │  features.  Press <Esc><Esc> to exit, <?> for Help, </> for Search.  Legend: [*] built-in  [ ]   │
 31   │  excluded  <M> module  < > module capable                                                        │
 32   │ ┌──────────────────────────────────────────────────────────────────────────────────────────────┐ │
 33   │ │                *** crosstool-NG behavior ***                                                 │ │
 34   │ │            [ ] Use obsolete features                                                         │ │
 35   │ │            [ ] Try features marked as EXPERIMENTAL                                           │ │
 36   │ │            [ ] Debug crosstool-NG                                                            │ │
 37   │ │                *** Paths ***                                                                 │ │
 38   │ │            (${HOME}/cross/src/ct-ng_rpi) Local tarballs directory                            │ │
 39   │ │            [*]   Save new tarballs                                                           │ │
 40   │ │            [ ] Prefer buildroot-style layout of the downloads                                │ │
                                                                                                                                                        


## 引用ファイルの問題
### Makefileの修正
環境に合わせてディレクトリとgccのバージョン修正
### コンパイルエラー
syscalls.c 中にシンタックスエラーが含まれるが、原因不明の為、試しにコメントアウトしたら正常にコンパイルできた
/* Forward prototypes.  */の範囲全部

## uart
sudo minicom
  /dev/ttyUSB0