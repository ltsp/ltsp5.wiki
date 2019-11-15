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
 `}`

 `chroot_packages() {`\
    `chroot=`
    `if [ -f $chroot/var/lib/dpkg/status ]; then`\
        `echo "packages in chroot: $chroot"`\
        `COLUMNS=200 dpkg --root=$chroot -l 'ltsp*' 'ldm*' | awk '/ltsp-client|ldm|ltspfs/{print ,,}'`\
        `echo`\
    `fi`\
 `}`

 `chroot_release() {`\
    `if [ -x $chroot/usr/bin/lsb_release ]; then`\
        `echo "chroot information: $chroot"`\
        `ROOT=$chroot ltsp-chroot lsb_release --all`\
        `echo`
    `fi`\
 `}`

<a name="ltsp_build_client"></>ltsp-build-client
-----------------

Jump to: [navigation](http://wiki.ltsp.org/wiki/Ltsp-build-client#mw-head), [search](http://wiki.ltsp.org/wiki/Ltsp-build-client#p-search)

|

Contents
--------

 [[hide](http://wiki.ltsp.org/wiki/Ltsp-build-client#)] 

-   [1 Usage](http://wiki.ltsp.org/wiki/Ltsp-build-client#Usage)
-   [2 Plugins](http://wiki.ltsp.org/wiki/Ltsp-build-client#Plugins)
    -   [2.1 Commandline](http://wiki.ltsp.org/wiki/Ltsp-build-client#Commandline)
    -   [2.2 Configure](http://wiki.ltsp.org/wiki/Ltsp-build-client#Configure)
    -   [2.3 Install](http://wiki.ltsp.org/wiki/Ltsp-build-client#Install)
    -   [2.4 Finalization](http://wiki.ltsp.org/wiki/Ltsp-build-client#Finalization)
    -   [2.5 Example](http://wiki.ltsp.org/wiki/Ltsp-build-client#Example)

 |

Usage
-----

The default behavior of ltsp-build-client can be configured with commandline options or using the [ltsp-build-client.conf](http://wiki.ltsp.org/wiki/Configuration#ltsp-build-client.conf "Configuration") configuration file.

| commandline option | config option | description | notes |
| arch | ARCH | set the target architecture |\
 |
| base | BASE | set the default base install directory | preferably, set this config in [ltsp-server.conf](http://wiki.ltsp.org/wiki/Configuration#ltsp-server.conf "Configuration") |
| chroot | CHROOT | set the name of the chroot | if not set, the value for arch becomes the name |
| config | - | load a user specific configuration file |\
 |
| debug | DEBUG | enable debug support |\
 |
| exclude | EXCLUDE | exclude packages from the initial chroot |\
 |
| purge-chroot | PURGE_CHROOT | purge existing LTSP chroot if present | think twice to set in config file |

The possible full usage is different for each distribution, refer to your [distro's installation](http://wiki.ltsp.org/wiki/Installation "Installation") page for those details. Also, the following command shows all distro specific options:

`user@server $``ltsp-build-client --extra-help`

[![Developer-24x24.png](http://wiki.ltsp.org/mediawiki/images/0/0f/Developer-24x24.png)](http://wiki.ltsp.org/wiki/File:Developer-24x24.png) Plugins
----------------------------------------------------------------------------------------------------------------------------------------------------

The command is able to perform a distro specific client installation by making use of plugins. When starting, plugins are called by the "load_plugins" function. Common plugins are [located](http://wiki.ltsp.org/wiki/Packaging "Packaging") in /usr/share/ltsp/plugins/ltsp-build-client/common, while vendor-specific plugins are defined in /usr/share/ltsp/plugins/ltsp-build-client/$DISTRO. If a distro plugin has the same filename as a common plugin, it will override the common plugin. The plugin code is used in different phases. A plugin typically only uses some of the available phases.

1.  commandline
2.  configure
3.  before-install
4.  install
5.  after-install
6.  finalization

### Commandline

Any commandline options for ltsp-build-client are defined here. The commandline argument itself can be specified as well as the value type (string or boolean). Also a description and an "advanced" flag for display in the regular help section or the advanced help section. The syntax is as follows:

add_option "<name>" "`eval_gettext "<description>"`" "<help section (advanced or regular)>" "<value type (false for string, true for boolean)>"

### Configure

Any commandline or config file options can be processed here. The commandline options will be available as $option_<argname>_value, where any dashes in the option name will be converted to underscores. The config file variables are available as is.

### Install

In this phase the initial chroot is built. This will obviously vary greatly for each distro.

### Finalization

In the finalization phase, you may want to install additional packages that needed custom configurations to other software before installing, such as a kernel (which may require certain initramfs tweaks). you may also want to copy the kernel images into a location accessible by tftp at this phase, or seed the chroot's /etc/ssh/ssh_known_hosts file with your server's public ssh keys.

### Example

/usr/share/ltsp/plugins/ltsp-build-client/Gentoo/020-rootpath

`

 case "$MODE" in
    commandline)
        add_option "purge-chroot" "`eval_gettext "purge existing LTSP chroot if present"`" "advanced" "false"
        ;;
    configure)
        if [ "true" = "$option_purge_chroot_value" ]; then
            PURGE_CHROOT="true"
        fi
        ;;
    before-install)
        export ROOT=$BASE/$CHROOT
        if [ -d $ROOT ] ; then
            if [ "true" = "$PURGE_CHROOT" ]; then
                # wipe it out, so we can try again
                rm --force --recursive --one-file-system "$ROOT"
            else
                echo "NOTE: Root directory $ROOT already exists, this will lead to problems, please remove it before trying again. Exiting."
                exit 0
            fi
        fi
        mkdir -p "$ROOT"
        ;;
 esac

`
