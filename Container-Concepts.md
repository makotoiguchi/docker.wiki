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

***
* On some references, binaries are placed only under <chroot>/bin/
* To-do: SSH with chroot