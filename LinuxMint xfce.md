# LinuxMint xfce

## Caps <-> Ctrl

```
setxkbmap -option "ctrl:swapcaps"
```

## Fcitx5

Linux Mintでは、ターミナルで
```
sudo apt update && sudo apt install fcitx5 fcitx5-mozc fcitx5-configtool
```
 を実行し、
「入力メソッド」で fcitx5 を選択して再ログインまたは再起動することでFcitx5を利用できます。
WaylandとXorgの両方に対応しており、日本語入力（Mozc）を安定して使える次世代の入力メソッドフレームワークです。

