# Q1: I met permission error printed by oh-my-zsh
## A1: Execute `compaudit | xargs chmod g-w,o-w` and it should be corrected. I broke permission when I was making Image.
# Q2: I want to link my folder in phone to Fedora, what should I do?
## A2: In Termux, execute `termux-setup-storage` and allow permission request to init storage to allow Termux access your file, then go to storage folder, create a link of your file to `~/fedora_cn/root` folder[^1].
# Q3:VNC prints an error about file is locked
## Execute `rm -rf /tmp/.X*` to solve it. I recommend to ececute `vncserver -kill :1` each time you have launched vncserver and you want to exit it safely. Also, doing this can prevent file is locked error appeared again.
[^1]: Use `ln -s` is recommended.