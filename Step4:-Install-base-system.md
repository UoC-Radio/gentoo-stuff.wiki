## Objectives
* Install portage
* Install some needed tools temporarily
* Grab and use the gentoo-stuff repository (this one) for configuring portage
* Switch to the appropriate portage profile
* Create make.conf.host, the host-specific make.conf
* Create necessary files and directories
* Create /etc/fstab
* Update world set with optimizations disabled and without ccache
* Install ccache and remaining tools
* Enable optimizations and ccache
* Update world set again with circular dependencies resolved

## Procedure
Follow the handbook up to the point where you execute emerge-webrsync

Install git (without any extras -except curl for https- and without putting it to the world profile for now -it’ll be brought in as a dependency later on-):

`USE=“-gpg -iconv -nls -pcre -perl -python -webdav” emerge -va1 dev-vcs/git`

Install cpuid2cpuflags (again temporarily), that will be used later on when creating a host-specific make.conf.host file:

`emerge -va1 cpuid2cpuflags`

### Clone and install gentoo-stuff reporitory

`cd /root`

`git clone https://github.com/UoC-Radio/gentoo-stuff.git`

Delete /etc/portage and mount /root/gentoo-stuff/portage to /etc/portage. We do that since etc-config has a bug and can't work properly if /etc/portage is a symbolic link.

`rm -rf /etc/portage`

`mkdir /etc/portage`

`mount -obind /root/gentoo-stuff/portage /etc/portage`


### Switch to the hardened/linux/amd64/no-multilib profile

`eselect profile list`

`eselect profile set X`

(where X the number corresponding to the target profile, in my case it was 14)


### Create /etc/portage/make.conf.host
This file is used as part of the main make.conf and includes host-specific use flags / configuration, so that we have a common structure on make.conf across all our hosts and keep the hw-specific part on a separate file (we have these files on a private git repo and use a script to create symlinks from make.conf.host.<hostname> to /etc/portage/make.conf.host). Use the provided make.conf.host.vmware -used for our test image- as a guide. You may also use cpuid2cpuflags that was previously installed to fill in the cpu flags of your cpu.

### Disable GRAPHITE/LTO optimizations
Before using them, we need to update the toolchain, so for now disable them. Comment out (add a # in front) for now the following lines on /etc/portage/make.conf
* GRAPHITE=…
* LTO=…
* LDFLAGS=…
* CCACHE=…

Also remove ccache from FEATURES

### Create standard package.use and package.keywords 
This is done so that portage doesn’t mess with our own stuff on package-config and keywords-base

`touch /etc/portage/package.use/package.use`

`touch /etc/portage/package.keywords/package.keywords`


### Create /var/tmp/notmpfs
We build most packages inside a tmpfs (ram-based fs, building stuff there is much faster), but some packages are too large to fit there, so we create this dir to use for building big packages.

`mkdir /var/tmp/notmpfs`


### Create /etc/fstab
* Put a rule for mounting /root/gentoo-stuff/portage to /etc/portage, so that we don't have to do it every time manualy
* Put a rule to put /var/tmp/portage on tmpfs
* Don't automount (dump) /boot since we don't want it to be mounted, since we'll only be accessing it when upgrading the kernel and we don't want risking any corruption there (remember it's fat32).

Example:

`<fs>		<mountpoint>		<type>	<opts>						<dump/pass>`

`/dev/sda4	/			ext4	relatime						0 1`

`/dev/sda3	/var			ext4	relatime						0 2`

`/root/gentoo-stuff/portage	/etc/portage	auto	bind						0 0`

`tmpfs		/var/tmp/portage	tmpfs	uid=portage,gid=portage,mode=755,size=2048M,noatime	0 0`


### Update word set
Now update world set for the first time, to account for the changes that gentoo-stuff brought in. Use --autounmask-write to let portage resolve any issues with missing flags etc at that time. Note that you'll probably get circular dependencies. Portage will tell you how to fix them, note that any changes should go to /etc/portage/package.use/package.use, don't mess with /etc/portage/package.use/package-options. Also don't forget to run etc-update if needed.

`emerge -vauDN @world`


### Install ccache and the remaining tools
We are going to need these later and / or are being used by our scripts. Note, leave ccache as the last one so that we don't cache anything at this point.

`emerge -va eix, gentoolkit, layman`

`eix-update`

`emerge -va ccache`

### Install gentoo-keys
Since we want to verify the signatures on portage tree, we need to get the gpg keys from Gentoo

`emerge -va gentoo-keys`


### Enable GRAPHITE/LTO
Time to turn ccache and GRAPHITE/LTO, revert any changes to /etc/portage/make.conf by removing any changes from the local git repository clone:

`cd /root/gentoo-stuff`

`git checkout -f`

For the LTO gcc plugin, we need to put a symbolic link in order for bfd linker to use it (note that we do that on gentoo-update.sh):

`mkdir -p /usr/x86_64-pc-linux-gnu/binutils-bin/lib/bfd-plugins/`

`ln -s /usr/libexec/gcc/x86_64-pc-linux-gnu/<gcc version>/liblto_plugin.so.0.0.0 /usr/x86_64-pc-linux-gnu/binutils-bin/lib/bfd-plugins/`

### Update world again
Clean up /etc/portage/package.use/package.use, to undo the changes we did regarding circular dependencies (since the packages are now installed there shouldn't be an issue).

`echo "" > /etc/portage/package.use/package.use`

Update world set again, use --autounmask-write / etc-update if needed to resolve any missing use flags (portage will use package.use, our package-options should remain untouched)

`emerge -vauDN @world`


### For more infos
https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base

https://wiki.gentoo.org/wiki/CPU_FLAGS_X86