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


# LXC and LXD

Install and config:
```
sudo apt-get isntall lxd lxd-client
sudo lxd init
```
Default lxd network: lxdbr0
Random subnet, ex: 10.145.251.1


## Commands
```
# creating and run container from image (with random name or specified name)
# Repo: https://us.images.linuxcontainers.org/
sudo lxc launch ubuntu:16.04
sudo lxc launch ubuntu:16.04 ubuntuiguchi

# list containers
# IP is part of the configured subnet. 
sudo lxc list
+-----------------+---------+-----------------------+------+------------+-----------+
|      NAME       |  STATE  |         IPV4          | IPV6 |    TYPE    | SNAPSHOTS |
+-----------------+---------+-----------------------+------+------------+-----------+
| exciting-lizard | RUNNING | 10.145.251.151 (eth0) |      | PERSISTENT | 0         |
+-----------------+---------+-----------------------+------+------------+-----------+
| ubuntuiguchi    | RUNNING | 10.145.251.28 (eth0)  |      | PERSISTENT | 0         |
+-----------------+---------+-----------------------+------+------------+-----------+
```
