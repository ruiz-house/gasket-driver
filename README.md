# Coral Gasket Driver

The Coral Gasket Driver allows usage of the [Coral EdgeTPU](https://coral.ai/) on Linux systems. The driver contains two modules:

* Gasket: Gasket (Google ASIC Software, Kernel Extensions, and Tools) is a top level driver for lightweight communication with Google ASICs.
* Apex: Apex refers to the [EdgeTPU v1](https://coral.ai/technology)

This repo contains both the source for direct integration into a kernel tree as well as the necessary files to generate a Debian DKMS package.

## Building Debian DKMS pacakge

From the top level directory, execute:

```
debuild -us -uc -tc -b
```

## Ubuntu 26.04 LTS

Build the DKMS source package as an ordinary user:

```sh
sudo apt-get update
sudo apt-get install build-essential debhelper dkms dh-dkms fakeroot
dpkg-buildpackage -us -uc -b
```

Ubuntu 26.04 packages the debhelper DKMS integration separately as `dh-dkms`; installing
`dkms` alone does not provide the helper used by `debian/rules`. Building the Debian package
does not compile or load a kernel module.

On the machine that will use the PCIe Coral, install headers for its running kernel before
installing the package. Stop applications using the Coral first and use a maintenance window.
Run these commands on that machine, not in an unrelated build container:

```sh
sudo apt-get install "linux-headers-$(uname -r)" dkms
sudo dpkg -i ../gasket-dkms_1.0-18+ruiz1_all.deb
dkms status
```

The `+ruiz1` package revision distinguishes this fork's build from upstream `1.0-18`.
DKMS builds for installed kernels with available headers. Reboot into the target
kernel, then check `lspci -nnk`, `/dev/apex_0`, and `/sys/class/apex/apex_0/status`.
The existing udev rule grants access to the `apex` group; an application user added to that
group must start a new login session before it receives the new membership.

This branch's kernel API changes were tested with Ubuntu 26.04.1 and kernel
`7.0.0-43-generic` in a VM with the physical PCIe Coral passed through. Secure Boot was
disabled in that test. If Secure Boot is enabled on the target machine, DKMS module signing
and key enrollment must also be completed; an unsigned module may not load.

Containers share the host kernel. Building a source package in an Ubuntu 26.04 container
does not test the Ubuntu 26.04 kernel, module loading, or device operation. This repository
does not install the userspace `libedgetpu` delegate or a Python interpreter.
