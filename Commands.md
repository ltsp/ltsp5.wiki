-   [1 ltsp-info](#ltsp_info)
-   [2 ltsp-build-client](#ltsp_build_client)
-   [3 ltsp-update-image](#ltsp_update_image)
-   [4 ltsp-update-sshkeys](#ltsp_update_sshkeys)
-   [5 ltsp-update-kernels](#ltsp_update_kernels)
-   [6 ltsp-config](#ltsp_config)
-   [7 ltsp-chroot](#ltsp_chroot)
-   [8 ltsp-local-apps](#ltsp_local_apps)
-   [9 ltsp-remote-apps](#ltsp_remote_apps)
-   [10 nbdswapd](#ltsp_nbdswapd)

<a name="ltsp_info"></a>ltsp-info
---------

This server command shows information about your LTSP installation, server packages, and related client packages from each chroot in $BASE.

Usage
-----

`root@server #``ltsp-info`

Extensions
----------

Retrieving package information is distro specific. For this command to fully work on a distro, some distro-specific functions have to written to retrieve this package information. These functions are *server_packages()*, *chroot_packages()* and *chroot_release()*.

### Example

/usr/share/ltsp/ltsp-info-functions

` # Debian-specific function overrides for ltsp-info`\
 `server_packages() {`\
    `echo server packages:`\
    `COLUMNS=200 dpkg -l 'ltsp*' 'ldm*' | awk '/ltsp|ldm/{print ,,}'`\
    `echo`
 `}`\

 `chroot_packages() {`\
    `chroot=`
    `if [ -f $chroot/var/lib/dpkg/status ]; then`\
        `echo "packages in chroot: $chroot"`\
        `COLUMNS=200 dpkg --root=$chroot -l 'ltsp*' 'ldm*' | awk '/ltsp-client|ldm|ltspfs/{print ,,}'`\
        `echo`\
    `fi`\
 `}`\

 `chroot_release() {`\
    `if [ -x $chroot/usr/bin/lsb_release ]; then`\
        `echo "chroot information: $chroot"`\
        `ROOT=$chroot ltsp-chroot lsb_release --all`\
        `echo`
    `fi`\
 `}`\

