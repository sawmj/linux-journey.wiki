#  Arch Linux Installation
## For Lenovo Y700

nomodeset #nomore needed

loadkeys la-latin1 #not needed as well

### Networking

dhcpcd  
netctl /etc/netctl/example/wireless_wpa
Wifi-menu

### Partitioning Disk

** CHECK PARTITIONS**

Lsblk 
Fdisk -l


gdisk / cfdisk 
o(format) 
a(bootable)
n (new)
type 82 (swap partition)
w
8300hexcode


cgdisk /dev/sda

1 GiB Boot EF00(UEFI) (Bios = ef02)

8 GiB Swap 8200

HexCOde for root default 8300


Boot = mkfs.fat -F32 /dev/sdaX

Swap = mkswap /dev/sdaX … swapon /dev/sdaX

Root = mkfs.ext4 /dev/sdaX

---



MOUNT


mkdir /mnt/boot && mount /dev /mnt/boot
mkdir -p /mnt/boot/efi && mount /dev /mnt/boot/efi



### Synchronization the mirror by speed

pacman -Sy
pacman -S reflector

reflector --verbose --latest 5 --sort rate --save /etc/pacman.d/mirrorlist


### Installing Base packs

pacstrap -i /mnt base base-devel



### FSTAB
$ genfstab -U /mnt >> /mnt/etc/fstab


### CHROOT
$ arch-chroot /mnt



### Local
/etc/locale.gen UNCOMMENT
$ locale-gen

$ echo LANG=en_US.UTF-8 > /etc/locale.conf


### Time Zone
$ ln -sf /usr/share/zoneinfo/Region/City /etc/localtime

$ hwclock --systohc








### Grub

$ pacman -S grub-bios grub efibootmgr

$ grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=grub

$ grub-install /dev/sda

$ mkinitcpio -p linux

$ grub-mkconfig -o /boot/grub/grub.cfg

**...................................................**

### User group

$ useradd -m -G wheel -s /bin/bash soo
$ passwd soo

### Sudo

$ visudo


### Hostname

$ echo Arch > /etc/hostname
$ nano /etc/hotsname


### Multilib

$ nano /etc/pacman.conf


### Networking Packages 
**# You need to install it after CHROOT**

iw wpa_supplicant dialog ppp network-manager-applet

$ systemctl enable NetworkManager





### Audio 

alsamixer  speaker-test -c 2
pulseaudio








### Video & Sound drivers

xorg xorg-apps xorg-server xorg-xinit xterm bumblebee



###         INTEL Graphic Driver


xf86-video-intel
mesa
lib32-mesa


###         NVIDIA Graphic Driver


nvidia
nvidia-utils
lib32-nvidia-utils


### ADDITTIONAL  

Mesa-demos (testing/ glxinfo + glxgears)

glxinfo | grep "OpenGL renderer string"

glxgears


Nvidia-setting

optimus-managerAUR


 bbswitch for power saving and optimus-manager-qtAUR for system tray applet.








        ### DE
    

Lightdm lightdm-gtk-greeter lightdm-gtk-greeter-setting


xfce4 xfce4-goodies

$cp /etc/X11/xinit/xinitrc ~/.xinitrc
$ add exec startxfce4

### Others

bash-completion
Terminal Konsole
Flashplugin
Xf86-input-synaptics.
Vlc

----
Rofi 
Dmenu
blueman
Plank
Compiz
Conky
Dockbarx
Emerald
Weechat

