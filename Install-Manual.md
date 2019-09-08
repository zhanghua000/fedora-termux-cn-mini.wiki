# Preparation:<br/>
- Termux:[^1]
- an Android Phone which has aarch64 CPU
- Software packages
   - Just execute this:<br/> `pkg update && pkg upgrade && pkg install git wget proot -y`
# Online installation:<br/>
Execute`wget https://raw.githubusercontent.com/zhanghua000/fedora-termux-cn-mini/master/Install.sh && chmod +x Install.sh && sh Install.sh`
# Offline Installation:<br/>
- Download Image:<br/>
You can get image from one of the addresses in `ADDRESS.md`
- Install image:<br/>
Put image with `offline_install.sh` together and execute shell scripts. Note: Image will be deleted when installation is finished.
[^1]: You can get Termux at Google Play or F-Droid.