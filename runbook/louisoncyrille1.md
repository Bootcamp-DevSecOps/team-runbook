	Is the server healthy?


free -h ; 

checks; This command helps check the RAM usage and available memory
My output;
               total        used        free      shared  buff/cache   available
Mem:           6.6Gi       574Mi       5.9Gi       4.7Mi       314Mi       6.1Gi
Swap:          2.0Gi          0B       2.0Gi

Bad result; total    used    free   shared  buff/cache  available
Mem:           8Gi     7.8Gi   100Mi   500Mi     100Mi       50Mi
Swap:          2Gi     2Gi       0Btotal    used    free   shared  buff/cache  available
Mem:           8Gi     7.8Gi   100Mi   500Mi     100Mi       50Mi
Swap:          2Gi     2Gi       0B

df -h : 

check; the disk space and available storage

my Output; Filesystem      Size  Used Avail Use% Mounted on
none            3.4G     0  3.4G   0% /usr/lib/modules/6.18.58.1-microsoft-standard-WSL2

Bad result; total    used    free   shared  buff/cache  available
Mem:           8Gi     7.8Gi   100Mi   500Mi     100Mi       50Mi
Swap:          2Gi     2Gi       0Btotal    used    free   shared  buff/cache  available
Mem:           8Gi     7.8Gi   100Mi   500Mi     100Mi       50Mi
Swap:          2Gi     2Gi       0B

top ; checks the running processes, CPU and memory usage
My output; 13:17:44 up 17:38,  1 user,  load average: 0.02, 0.01, 0.00
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie
Bad result; 13:17:44 up 17:38,  1 user,  load average: 0.02, 0.01, 0.00
Tasks:  46 total,   1 running,  45 sleeping,   0 stopped,   0 zombie

ps aux ; List running processes on the server
My Output; USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.2  24604 15712 ?        Ss   Dec04   0:09
Bad Result;USER     PID  %CPU  %MEM  COMMAND
root    1234  99.0  80.0  /usr/bin/example
