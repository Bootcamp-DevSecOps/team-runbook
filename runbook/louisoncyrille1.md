Is the Server healthy?
free -h
               total        used        free      shared  buff/cache   available
Mem:           6.6Gi       574Mi       5.9Gi       4.7Mi       314Mi       6.1Gi
Swap:          2.0Gi          0B       2.0Gi
 df -h
Filesystem      Size  Used Avail Use% Mounted on
none            3.4G     0  3.4G   0% /usr/lib/modules/6.18.58.1-microsoft-standard-WSL2
/dev/sdb         97M   97M     0 100% /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2
none            3.4G  4.0K  3.4G   1% /mnt/wsl
drivers         475G  122G  354G  26% /usr/lib/wsl/drivers
/dev/sdd       1007G  1.8G  954G   1% /
none            3.4G  292K  3.4G   1% /mnt/wslg
none            3.4G     0  3.4G   0% /usr/lib/wsl/lib
rootfs          3.4G  3.4M  3.4G   1% /init
none            3.4G  828K  3.4G   1% /run
none            3.4G     0  3.4G   0% /run/lock
none            3.4G     0  3.4G   0% /run/shm
none            3.4G  104K  3.4G   1% /mnt/wslg/versions.txt
none            3.4G  104K  3.4G   1% /mnt/wslg/doc
C:\             475G  122G  354G  26% /mnt/c
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           3.4G     0  3.4G   0% /tmp

 top
top - 13:17:44 up 17:38,  1 user,  load average: 0.02, 0.01, 0.00
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  1.2 sy,  0.0 ni, 98.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   6803.6 total,   6059.2 free,    575.2 used,    314.1 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   6228.4 avail Mem
 PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  21016 cyrille   20   0    8172   5616   3520 R   9.1   0.1   0:00.01 top
      1 root      20   0   24604  15712  11724 S   0.0   0.2   0:09.76 systemd
      2 root      20   0    3820   2520   2392 S   0.0   0.0   0:01.76 init-systemd(Ub
      3 root      20   0    3680   2216   2120 S   0.0   0.0   0:00.00 init-watcher
      7 root      20   0    3820   2296   2184 S   0.0   0.0   0:00.00 init
     59 root      19  -1   50416  20416  19076 S   0.0   0.3   0:29.10 systemd-journal
     97 root      20   0   35412  12420   9296 S   0.0   0.2   0:46.02 systemd-udevd
     99 systemd+  20   0   22448  14396  11912 S   0.0   0.2   0:01.09 systemd-resolve
    122 root      20   0  306680   8564   1512 S   0.0   0.1   0:00.81 snapfuse
    123 root      20   0  232948   2488   1540 S   0.0   0.0   0:00.14 snapfuse
    124 root      20   0  233080   1920   1556 S   0.0   0.0   0:00.27 snapfuse
    152 root      20   0    2888   2016   1884 S   0.0   0.0   0:00.12 chronyd-starter
    153 root      20   0    4472   3092   2844 S   0.0   0.0   0:00.35 cron

 ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.2  24604 15712 ?        Ss   Dec04   0:09 /sbin/init
root           2  0.0  0.0   3820  2520 hvc0     Sl+  Dec04   0:01 /init
root           3  0.0  0.0   3680  2216 hvc0     S+   Dec04   0:00 init-watcher
root           7  0.0  0.0   3820  2296 hvc0     Sl+  Dec04   0:00 plan9 --control-socket 7 --log-level 4 --server-fd 8 --pipe-fd 10 --log-truncate
root          59  0.0  0.2  50416 20416 ?        S<s  Dec04   0:29 /usr/lib/systemd/systemd-journald
root          97  0.0  0.1  35412 12420 ?        Ss   Dec04   0:46 /usr/lib/systemd/systemd-udevd
systemd+      99  0.0  0.2  22448 14396 ?        Ss   Dec04   0:01 /usr/lib/systemd/systemd-resolved
root         122  0.0  0.1 306680  8564 ?        Ssl  Dec04   0:00 snapfuse /var/lib/snapd/snaps/core_17292.snap /snap/core/17292 -o ro,nodev,allow_other,su
root         123  0.0  0.0 232948  2488 ?        Ssl  Dec04   0:00 snapfuse /var/lib/snapd/snaps/ufw_653.snap /snap/ufw/653 -o ro,nodev,allow_other,suid
root         124  0.0  0.0 233080  1920 ?        Ssl  Dec04   0:00 snapfuse /var/lib/snapd/snaps/snapd_28332.snap /snap/snapd/28332 -o ro,nodev,allow_other,
root         152  0.0  0.0   2888  2016 ?        Ss   Dec04   0:00 /bin/sh /usr/lib/systemd/scripts/chronyd-starter.sh -n -F 1
root         153  0.0  0.0   4472  3092 ?        Ss   Dec04   0:00 /usr/sbin/cron -f -P

