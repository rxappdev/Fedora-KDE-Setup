# Fedora-KDE-Setup
Step by step setup for Fedora 43 KDE

This is for people using NVidia graphics cards. (Should work for anyone using RTX 20X0 cards or never, but for now even GTX 10X0 cards).

It's mostly my own notes on how to setup Fedora but can be used by anyone.


## Install Fedora 43 KDE from iso.


```
Recommended:
Increase /boot partition to 10 GB so you can keep more kernels. Not required.
I prefer using ext4 as my file system as it is one of the most proven, compatible and fastest file systems (up to 10x faster than btrfs etc).


In System Settings > Window Management > KWin Scripts > Get New..
Install Mouse Tiler
Install Remember Window Positions

For making backups (if you use ext4):
sudo dnf install timeshift

I like to setup timeshift as the first app, and configure backups right away. Make one manual backup before I start updating the system.

sudo dnf update --refresh
sudo fwupdmgr get-updates
sudo fwupdmgr update

sudo reboot

::RPM Fusion::
https://rpmfusion.org/

sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1

sudo dnf update @core
sudo dnf install rpmfusion-\*-appstream-data

::Multimedia::
sudo dnf swap ffmpeg-free ffmpeg --allowerasing
sudo dnf update @multimedia --setopt="install_weak_deps=False" --exclude=PackageKit-gstreamer-plugin
sudo dnf install libva-nvidia-driver.{i686,x86_64}

::DVD playback::
sudo dnf install rpmfusion-free-release-tainted
sudo dnf install libdvdcss

::Various firmwares::
sudo dnf install rpmfusion-nonfree-release-tainted
sudo dnf --repo=rpmfusion-nonfree-tainted install "*-firmware"

::NVidia Driver::
sudo dnf install akmod-nvidia
sudo dnf install xorg-x11-drv-nvidia-cuda

Check if akmod is done building with - this can take up to 5 minutes, so be patient and check until it's done (if you see "modinfo: ERROR: Module nvidia not found." it is not done yet):
modinfo -F version nvidia

sudo dnf install libva-nvidia-driver libva-utils vdpauinfo

sudo reboot

This will now print a lot of information about your card:
vdpauinfo

Same with this:
nvidia-smi

::Install Brave Browser::
sudo dnf config-manager addrepo --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
sudo dnf install brave-browser

Enable HDR by right clicking Brave in start menu, Edit Application... and change Command-line arguments from %U to:
%U --disable-features=WaylandWpColorManagerV1

If you have any crashes/lag/stuttering/random problems follow my guide on how to downgrade on a more stable kernel:
https://www.reddit.com/r/Fedora/comments/1qapprf/downgrade_fedora_43_kde_kernel_if_you_are_facing/

::Hide grub during boot::
sudo grub2-editenv - set menu_auto_hide=2
#sudo grub2-mkconfig -o /etc/grub2.cfg

::Speed up boot::
sudo systemctl disable NetworkManager-wait-online.service

::Increase number of kernels to keep (if you increased size of /boot partition to 10 GB during installation)::
sudo nano /etc/dnf/dnf.conf

After main add:
installonly_limit=20

Save with Ctrl+X then y.
```
