## Objectives
* Configure system through systemd
* Reboot again for the configuration to take effect
* Install uoc-radio-overlay
* Rebuild everything so that the optimizations become effective system-wide
* Cleanup any remaining packages and downloaded files
* Install desktop environment, browser and some basic packages
* Install audio apps

## Procedure
Login as root, setup the network manually or by using dhcpcd / dhclient and follow the link below to configure the system using systemd. Here is an example:

`dhcpcd`

`systemd-machine-id-setup`

`hostnamectl set-hostname <hostname>`

`localectl set-locale LANG=en_US.utf8`

`localectl set-keymap en gr`

`timedatectl set-timezone Europe/Athens`

`timedatectl set-ntp true`

Re-boot to make sure everything is set properly

### Install uoc-radio-overlay
`layman -o https://github.com/UoC-Radio/uoc-radio-overlay/raw/master/repositories.xml -f -a uoc-radio`

### Rebuild everything
Note that this will take time, even with ccache in place. We do it to make sure that all packages are built with proper optimizations and use flags. We also make sure /etc/ is up to date and set the file capability bits.

`emerge -euDN @world --keep-going --quiet`

`etc-update`

`cd /root/gentoo-stuff`

`./fixcaps.sh`

### Cleanup
`emerge --depclean`

`eclean -d distfiles`

### Install desktop and some basic apps
We are finally done with the base distro, now it's time to install some apps, starting from the desktop environment. Since we don't want to bloat our system with useless stuff (we can install any package we want in case we need it), we start with gnome-light and gedit. Since we want a unified look between gtk and qt apps we use the vertex-theme and vertex-icon-theme. To make sure qt and wayland can work together, we also install qtwayland. Finally to improve font rendering we use infinality-ultimate-meta.

Basic apps include file-roller with unrar, firefox with adobe-flash plugin (we'll hopefully get rid of flash at some point), ntfs3g, nfs-utils (for mounting /home etc later on from NAS), qjackctl for managing jack (jack should be already installed as a dependency) and alsa-utils for the mixer etc.

For audio apps we use our own stuff such as icestreamer for broadcasting, audio-scheduler for playing stuff when there is no live show planed, audio-coffin for recording shows and for audio logs (on the mastering pc), jmpxrds for generating the MPX signal for FM broadcasting and calf for any post-processing needed.

Other apps we use include audacious, mixxx, vlc, ardour and audacity (mainly for recording spots/jingles).

You 'll probably want to enable NetworkManager so that the network is auto-configured

`systemctl enable NetworkManager`

`systemctl start NetworkManager`

and we also suggest that you try out using Wayland instead of X, just use the properties button on gdm when logging in (on the password screen).

### Further infos
https://wiki.gentoo.org/wiki/Systemd

https://wiki.gentoo.org/wiki/Fontconfig

https://forums.gentoo.org/viewtopic-t-993030.html