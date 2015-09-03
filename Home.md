Zunda's personal memo to improve fcitx-skk for myself

I want to
- Use CapsLock-j to switch to Hiragana mode when CapsLock is mapped to Ctrl
- Start fcitx-skk in half-latin mode

# Prep

On Xubuntu 15.04:

```
$ cd ~/tmp
$ apt-get source fcitx-skk
$ cd ~/local/src
$ git clone git@github.com:zunda/fcitx-skk.git
$ cd fcitx-skk
$ cd -pr ~/tmp/fcitx-skk/debian .
$ sudo apt-get install debhelper cmake fcitx-libs-dev libskk-dev libqt4-dev
$ dpkg-buildpackage -rfakeroot -uc -b
$ sudo dpkg -i ../fcitx-skk_0.1.1-1_amd64.deb 
```
