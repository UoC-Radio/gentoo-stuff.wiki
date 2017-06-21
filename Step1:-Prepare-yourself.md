Before you start make sure to read the AMD64 Gentoo Handbook and understand the installation process of a standard Gentoo installation and in general how Gentoo works:

https://wiki.gentoo.org/wiki/Handbook:AMD64

Also for general troubleshooting, this wiki article is also useful:

https://wiki.gentoo.org/wiki/Troubleshooting

We are using systemd for our init system so make sure you get an idea of how systemd works and what it does:

https://wiki.gentoo.org/wiki/Systemd

We'll use a hardware-specific set of flags for the compiler and the various applications. We'll also use LTO and Graphite so make sure you get an idea of what's going on:
* https://wiki.gentoo.org/wiki/GCC_optimization
* https://wiki.gentoo.org/wiki/Safe_CFLAGS
* https://gcc.gnu.org/wiki/LinkTimeOptimization
* https://gcc.gnu.org/wiki/Graphite/
* http://yuguangzhang.com/blog/enabling-gcc-graphite-and-lto-on-gentoo/

We'll configure and compile our own kernel, so make sure you get an idea of how this is done:
https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide

We'll use our own overlay (from the uoc-radio-overlay repository), so make sure you understand what a Gentoo overlay is and how it works:
https://wiki.gentoo.org/wiki/Ebuild_repository

Some other stuff we use, that can also be found on the scripts:
* Eix (https://wiki.gentoo.org/wiki/Eix)
* Ccache (https://ccache.samba.org/)
* Gentoolkit (https://wiki.gentoo.org/wiki/Gentoolkit)
* Layman (https://wiki.gentoo.org/wiki/Layman)

When you feel ready, download the minimal installation cd or the livedvd
https://www.gentoo.org/downloads/