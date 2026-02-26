For easy iteration and deployment, this project uses **TFTP** and **NFS** boot over ethernet. This is a hands-off way of enabling deployment of new builds without re-flashing and booting from an SD card. The SD card is still present in the system with the minimal files needed to enable this.

## SD Card Contents
* MLO (SPL)
* u-boot.img (U-boot proper)
* boot.scr (mkimage-compiled U-boot script)

On power-up, BBB runs MLO -> u-boot.img -> executes /boot.scr

### boot.scr
This script runs during boot to enable TFTP + NFS. 
* Set static IPs (BBB=192.168.7.2, host=192.168.7.1)
* TFTP fetch zImage + am335x-boneblack.dtb from the host
* boot the kernel with args saying "root filesystem is over NFS from the host"

To compile: \
Execute `make_bootscr.sh`, which uses `bootscr.cmd` and calls `mkimage` on it.  

# Workflow Steps
1) Setup SD card with necessary files
2) Execute `host_setup_netboot.sh`
> * Installs packages
> * Configures host static IPs (only if they aren't already configured)
> * Sets up & creates TFTP server located `/srv/tftp` & starts `tftpd-hpa`
> * Sets up NFS root filesystem located `/srv/nfs/bbb` & starts `nfs-kernel-server`
3) Make changes to kernel or userspace & rebuild with buildroot
4) Execute `deploy_netboot.sh`
> * `cp` kernel & DTB to TFTP directory
> * syncs and unzips generated rootfs to NFS directory
4) Reboot BBB for changes to take place