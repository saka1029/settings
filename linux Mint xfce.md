# LinuxMint xfce

## Caps <-> Ctrl

以下を.profileに追加する。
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
FEPのオンオフは「Fcitxの設定」を起動し、「グローバルオプション→入力メソッドの切換」で
「無変換キー」などを追加する。

