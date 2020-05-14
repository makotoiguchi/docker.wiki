# Virtualization

Hypervisor - provides virtual hardware

Type 1 hypervisor (bare-metal) - hardware: MS Hyper-V, VMWare ESXi
Type 2 hypervisor (hosted) - software: Virtual PC, Virtual Box, VMWare Workstation

## LXC
Linux Containers - between chroot'd and a full VM environment.
OS-level virtualization that relies on linux kernel cgroups.
Older Docker versions used LXC for virtualization.
Initially, the virtualized OS could only be OS that shared the same Kernel (Linux on Linux).


# Container

Ubuntu desktop
* Python 2
* Apache
* LXD Run -> Linux Container
   * Python 3
   * Mount point --> invokes the host Linux Kernel
* SELinux / App Armour - controls the access to apps, process and file system.
