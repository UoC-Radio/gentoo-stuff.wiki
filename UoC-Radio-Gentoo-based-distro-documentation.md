# Welcome to the gentoo-stuff wiki!

On UoC Radio we decided to create our own Linux distribution, based on Gentoo Linux. Here is the rationale behind our decision:
* We can maintain a balance between a stable base system with up to date applications, something we could not do with other binary distros, since we either had a choice of having a stable system with way outdated apps, or having a totally unstable / testing system. Gentoo's masking / unmasking feature is ideal for that.
* We can get rid of all the useless dependencies and keep our system clean, for example on our current setup there are no QT4 programs or libraries and GTK2 is there mostly for Calf. Other stuff like qt-webkit/gtk-webkit that bloat the system for no reason are also gone. Check out our package.use/package-options file for more.
* We got rid of 32bit duplicate libraries etc, by using the no-multilib profile, we don't use any 32bit libraries / apps.
* The less stuff on the system the more resource-friendly it gets.
* The kernel images we tried on other distros sucked, the preempt-rt images also. We ended up having to compile a custom kernel to get decent latency for our audio setup anyway.
* It's also optimized for our hardware, using custom cpu flags, mtune=native etc
* Using LTO and Graphite when possible we reduce the footprint of the binaries and even gain a small performance improvement.
* Since we use that distro for services as well, security is also a concern, using Gentoo Hardened and limiting the usage of suid binaries with suidctl.conf allows for greater flexibility. We use file capabilities instead, for most packages bug reports to enable file caps have been submitted upstream, until then, we use the fixcaps.sh script after world updates.

## A few notes on the scripts:
* fixcaps.sh -> Re-sets the file capability bits on binaries that need special privileges to work, removing the need for having these binaries with suid bit set.
* gentoo-update.sh -> This script will update portage, layman and eix databases, perfomr a world update, clean up any remaining orphan packages, run fixcaps.sh mentioned above and finaly update the symbolic link to the lto plugin .so, in case of a gcc update.
* maintenance.sh -> This script will verify the integrity of the installed packages, perform some automated cleanup of old files and look for orphan files and leftovers on the system. The admin should manually review the generated file lists and remove orphan files.
* sign_module.sh -> Since we use signed modules when compiling our kernel, this script can be used to install off-tree modules, since they won't be able to load if they are not signed.

## Some notes on the distro
Since this distro is tailored to our needs and some config files (e.g. make.conf.host) are hardware related, we don't provide a binary repository that can be used directly, we might however provide iso or vm images in the future if there is enough interest. In other words for now you need to build this yourself from scratch. Have in mind that this repository is what we use on our hosts as well, so as we move forward or update them, this repository will also be updated. Consider this a rolling release.

# Installation steps

## Step1: Prepare yourself

Before you start make sure to read the AMD64 Gentoo Handbook and understand the installation process of a standard Gentoo installation and in general how Gentoo works:
https://wiki.gentoo.org/wiki/Handbook:AMD64

We are using systemd for our init system so make sure you get an idea of how systemd works and what it does
https://wiki.gentoo.org/wiki/Systemd

We'll use a hardware-specific set of flags for the compiler and the various applications. We'll also use LTO and Graphite so make sure you get an idea of what's going on:
https://wiki.gentoo.org/wiki/GCC_optimization
https://wiki.gentoo.org/wiki/Safe_CFLAGS
https://gcc.gnu.org/wiki/LinkTimeOptimization
https://gcc.gnu.org/wiki/Graphite/
http://yuguangzhang.com/blog/enabling-gcc-graphite-and-lto-on-gentoo/

We'll configure and compile our own kernel, so make sure you get an idea of how this is done:
https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide

We'll use our own overlay (from the uoc-radio-overlay repository), so make sure you understand what a Gentoo overlay is and how it works:
https://wiki.gentoo.org/wiki/Ebuild_repository

Some other stuff we use, that can also be found on the scripts:
Eix (https://wiki.gentoo.org/wiki/Eix)
Ccache (https://ccache.samba.org/)
Gentoolkit (https://wiki.gentoo.org/wiki/Gentoolkit)
Layman (https://wiki.gentoo.org/wiki/Layman)