To speed up development use [TFTP & NFS Boot](https://github.com/AuFries/envhub-platform/wiki/TFTP---NFS-Boot).

## CLI
A CLI has been added to the project which makes it easier to interact with buildroot. 
During development 3 profiles can be maintained.
1. prod
2. debug
3. qemu

The current profile and associated defconfig file are defined in .envhub in the base directory.

## Available commands
* `menuconfig`
* `saveconfig`
* `use`
* `build`
* `clean`
* `qemu`
* `qemu-build`
* `deploy`
* `current`
* `kmenuconfig`
* `ksaveconfig`
* `saveall`

### Viewing current profile
`make current`
```aufries@Aufries:~/Desktop/Projects/Envhub/envhub-platform$ make current
Repo: /home/aufries/Desktop/Projects/Envhub/envhub-platform
Active profile: debug
Active defconfig: envhub_dev_defconfig
Output dir: buildroot/output-debug
Config present: yes
External defconfig file: external/configs/envhub_dev_defconfig (exists)
Images present: yes
  rootfs: buildroot/output-debug/images/rootfs.ext4
```

### Switching profiles
`make use PROFILE=prod`
```
aufries@Aufries:~/Desktop/Projects/Envhub/envhub-platform$ make use PROFILE=prod
./envhub br:use prod
[envhub] Active profile:  prod
[envhub] Active defconfig: envhub_defconfig
[envhub] Output dir:      /home/aufries/Desktop/Projects/Envhub/envhub-platform/buildroot/output-prod
```

### Building profile
`make build`

### Deploying profile to TFTP + NFS servers
`make deploy`
```
aufries@Aufries:~/Desktop/Projects/Envhub/envhub-platform$ make deploy
sudo ./tools/deploy_netboot.sh
[*] Using OUTDIR: /home/aufries/Desktop/Projects/Envhub/envhub-platform/buildroot/output-debug
[*] Kernel src:   /home/aufries/Desktop/Projects/Envhub/envhub-platform/buildroot/output-debug/images/zImage
[*] DTB src:      /home/aufries/Desktop/Projects/Envhub/envhub-platform/buildroot/output-debug/images/am335x-boneblack-envhub.dtb
[*] Deploying kernel -> /srv/tftp/zImage
[*] Deploying dtb    -> /srv/tftp/am335x-boneblack.dtb
[*] Deploying rootfs to NFS (/srv/nfs/bbb) using mode: rsync
[*] Applying network guard to /srv/nfs/bbb/etc/init.d/S40network

[OK] Netboot deploy complete.
     TFTP: /srv/tftp/zImage and /srv/tftp/am335x-boneblack.dtb
     NFS:  /srv/nfs/bbb updated via rsync
Reboot the BBB to pick up changes.
```


### Using menuconfig
`make menuconfig`

### Saving menuconfig
`make saveconfig`

### Using linux-menuconfig
`make kmenuconfig`

### Saving linux config
`make ksaveconfig`

### Save all configs
`make saveall`

### Cleaning profile
`make clean CLEAN_MODE=distclean`





