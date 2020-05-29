# chroot
change root - changes the visible root folder of a process (and its children).
For example `/home/makoto` is chroot'd:
``` 
/ 
   bin/
   etc/
   usr/
   var/
   home/
      daniel/
      makoto/
         bin/
         etc/
         usr/
         var/
         home/
            iguchi/
```

## Quick example to create a chroot'd environment

Create folders for chroot:
```
# mkdir -p /home/john/lib64
# mkdir -p /home/john/bin
# mkdir -p /home/john/usr/bin
```

Add group and user:
```
# groupadd mygroup
# grep mygroup /etc/group
mygroup:x:1011:

#useradd -g mygroup doe
# grep doe /etc/passwd
doe:x:1004:1011::/home/doe:/bin/bash

# groups doe
doe : mygroup
``` 

Copy some binaries and their depencies:
```
# cp /usr/bin/ls /home/john/usr/bin/
# chmod 755 /home/john/usr/bin/ls
# ldd /usr/bin/ls
        linux-vdso.so.1 =>  (0x00007fffe511c000)
        libselinux.so.1 => /lib64/libselinux.so.1 (0x00007f53e3050000)
        libcap.so.2 => /lib64/libcap.so.2 (0x00007f53e2e4b000)
        libacl.so.1 => /lib64/libacl.so.1 (0x00007f53e2c42000)
        libc.so.6 => /lib64/libc.so.6 (0x00007f53e2875000)
        libpcre.so.1 => /lib64/libpcre.so.1 (0x00007f53e2613000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007f53e240f000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f53e3277000)
        libattr.so.1 => /lib64/libattr.so.1 (0x00007f53e220a000)
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00007f53e1fee000)

# cp /lib64/{libselinux.so.1,libcap.so.2,libacl.so.1,libc.so.6,libpcre.so.1,libdl.so.2,ld-linux-x86-64.so.2,libattr.so.1,libpthread.so.0} /home/john/lib64/

# cp /usr/bin/bash /home/john/bin/
# chmod 755 /home/john/bin/bash
# ldd /usr/bin/bash
        linux-vdso.so.1 =>  (0x00007ffd1d2c9000)
        libtinfo.so.5 => /lib64/libtinfo.so.5 (0x00007f1407d6f000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007f1407b6b000)
        libc.so.6 => /lib64/libc.so.6 (0x00007f140779e000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f1407f99000)

# cp /lib64/{libtinfo.so.5,libdl.so.2,libc.so.6,ld-linux-x86-64.so.2} /home/john/lib64/
```

Create a test file:
```
# echo "chrooted" > /home/john/test.txt
```

Create and test chroot'd environment:
```
# chroot /home/john /bin/bash
bash-4.2# pwd
/
bash-4.2# ls
bin lib64  test.txt  usr
bash-4.2# cat test.txt
bash: cat: command not found
bash-4.2# exit
exit
```

**Notes**
* On some references, binaries are placed only under <chroot>/bin/
* To-do: SSH with chroot

***
# Namespaces
Linux kernel may partition kernel resources so that one group of processes **sees** the same resources allocated to this group, while another group of processes sees different resources. It wraps a global resource, so its group of process sees it as their own isolated resource.

* User - security: UIDs and GUIDs. Can be nested up to 32 times
* IPC - inter process communication inside the same namespace
* UTS - unix time sharing. Allows different hostname and domain name on each process
* Mount - independent visible mount points
* PID - independent set of PIDs
* Network - independent network stack
* (Cgroups - limit the ability to **access** resources)

## Network Namespaces

Quick example to test a Network Namespace specific rule
```
$ sudo ip netns add sample1
$ sudo ip netns list
sample1

$ sudo iptables -L

$ sudo ip netns exec sample1 iptables -L
(only for this namespace)

$ sudo ip netns exec sample1 bash
(becomes root user of this net NS)
# iptables -L

# iptables -A INPUT -p tcp -m tcp --dport 80 -j ACCEPT
# iptables -L
(new rule added)

# exit

$ sudo iptables -L
(NS rule is not present)
```

***
# Cgroups or Control Groups (or Subsystems or Resource Controllers)
Allocate resources among user-defined groups of tasks (processes) running on a system.
Fine-grained control over allocating, prioritizing, denying, managing, and monitoring system resources. 
Limits/accounts for/isolates the access of a process to system resources.

> A subsystem is a kernel component that modifies the behavior of the processes in a cgroup.

* blkio - controls and monitors access to I/O on block devices by tasks in cgroups
* cpu - schedules CPU access to cgroups
* cpuacct - generates automatic reports on CPU resources used by the tasks in a cgroup, including tasks in child groups
* cpuset - pin process to a cpu, assigns individual CPUs and memory nodes to cgroups
* devices - allows or denies access to devices by tasks in a cgroup
* freezer - suspend/resume tasks in a cgroup
* memory - lgenerates automatic reports on memory resources used by the tasks in a cgroup, and sets limits on memory use of those tasks
* net_cls - ags network packets with a class identifier (classid) that allows the Linux traffic controller (tc) to identify packets originating from a particular cgroup. (Allows QoS)
* net_prio - provides a way to dynamically set the priority of network traffic per each network interface for applications within various cgroups