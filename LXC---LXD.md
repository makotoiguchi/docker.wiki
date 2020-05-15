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
sudo lxc launch images:alpine/3.11 alpineiguchi


# list containers
# IP is part of the configured subnet. 
sudo lxc list
+-----------------+---------+-----------------------+------+------------+-----------+
|      NAME       |  STATE  |         IPV4          | IPV6 |    TYPE    | SNAPSHOTS |
+-----------------+---------+-----------------------+------+------------+-----------+
| alpineiguchi    | RUNNING | 10.145.251.119 (eth0) |      | PERSISTENT | 0         |
+-----------------+---------+-----------------------+------+------------+-----------+
| exciting-lizard | RUNNING | 10.145.251.151 (eth0) |      | PERSISTENT | 0         |
+-----------------+---------+-----------------------+------+------------+-----------+
| ubuntuiguchi    | RUNNING | 10.145.251.28 (eth0)  |      | PERSISTENT | 0         |
+-----------------+---------+-----------------------+------+------------+-----------+

# List images
sudo lxc image list
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
| ALIAS | FINGERPRINT  | PUBLIC |                 DESCRIPTION                 |  ARCH  |   SIZE   |         UPLOAD DATE          |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
|       | a298f03f6ea4 | no     | Alpine 3.11 amd64 (20200514_13:00)          | x86_64 | 2.41MB   | May 15, 2020 at 2:41am (UTC) |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
|       | 2f34daaa78eb | no     | ubuntu 16.04 LTS amd64 (release) (20200430) | x86_64 | 159.81MB | May 15, 2020 at 2:33am (UTC) |
+-------+--------------+--------+---------------------------------------------+--------+----------+------------------------------+
```

Use container:
```
$ sudo lxc exec ubuntuiguchi -- /bin/bash
root@ubuntuiguchi:~# whoami
root
root@ubuntuiguchi:~# ifconfig
eth0      Link encap:Ethernet  HWaddr 00:16:3e:96:29:e0
          inet addr:10.145.251.28  Bcast:10.145.251.255  Mask:255.255.255.0
...
root@ubuntuiguchi:~# exit
exit
$
```

Check remote repositories:
```
sudo lxc remote list
+-----------------+------------------------------------------+---------------+--------+--------+
|      NAME       |                   URL                    |   PROTOCOL    | PUBLIC | STATIC |
+-----------------+------------------------------------------+---------------+--------+--------+
| images          | https://images.linuxcontainers.org       | simplestreams | YES    | NO     |
+-----------------+------------------------------------------+---------------+--------+--------+
| local (default) | unix://                                  | lxd           | NO     | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
| ubuntu          | https://cloud-images.ubuntu.com/releases | simplestreams | YES    | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
| ubuntu-daily    | https://cloud-images.ubuntu.com/daily    | simplestreams | YES    | YES    |
+-----------------+------------------------------------------+---------------+--------+--------+
```
