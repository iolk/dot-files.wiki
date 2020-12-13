## Configure ZSH

```bash
chsh -s /bin/zsh
```

## WiFi Connection

> The wired connection is not covered yet

If you installed the packages in the **"Install some useful stuff"** then:

```bash
systemctl enable systemd-networkd
systemctl enable systemd-resolver
systemctl enable iwd
systemctl start systemd-networkd
systemctl start systemd-resolver
systemctl start iwd

ln -sf /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf
```

Then run `iwctl` and connect to a wireless network

```bash
station wlan0 scan
station wlan0 get-networks
station wlan0 connect your_network
```

and then try to `ping google.com`. It should work.

## Add and log as a non-root user

First install `sudo` and allow the `wheel` group to run it

```bash
pacman -S sudo 
EDITOR=nano visudo
```

Then simply uncomment the `%wheel ALL=(ALL) ALL` line and add your user

```bash
useradd -m -G rfkill,uucp,wheel,tty,power,audio,users -s /bin/zsh your_fancy_username
passwd your_fancy_username
exit
```

References: [Sudo](https://wiki.archlinux.org/index.php/sudo) and [Users and groups](https://wiki.archlinux.org/index.php/Users_and_groups)

## Installing packages

**Optional:** if you want to speed-up the download you can run [reflector](https://wiki.archlinux.org/index.php/reflector):

```bash
sudo reflector --verbose --latest 30 --sort rate --save /etc/pacman.d/mirrorlist
```

Please install [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh) (check the link instructions)

Then to install all the packages:

```bash
cd ~
git clone https://github.com/iolk/dot-files.git
mv dot-files/* ./
mv dot-files/.* ./
rmdir dot-files
cat .pkg-list | xargs sudo apt-get install
```

> You can check and modify the packages in the .pkg-list if you want
