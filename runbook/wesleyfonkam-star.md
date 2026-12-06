C. Is the network OK?

ip a: is my machine configured correctly?

Check Output.
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1492 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:3d:59:5e brd ff:ff:ff:ff:ff:ff
    altname enx00155d3d595e
    inet 172.18.183.63/20 brd 172.18.191.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe3d:595e/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

Ping -c 4 google.com : Can I reach the network

Check output
PING google.com (142.250.154.101) 56(84) bytes of data.
64 bytes from bt-in-f101.1e100.net (142.250.154.101): icmp_seq=1 ttl=111 time=33.0 ms
64 bytes from bt-in-f101.1e100.net (142.250.154.101): icmp_seq=2 ttl=111 time=33.7 ms
64 bytes from bt-in-f101.1e100.net (142.250.154.101): icmp_seq=3 ttl=111 time=32.1 ms
64 bytes from bt-in-f101.1e100.net (142.250.154.101): icmp_seq=4 ttl=111 time=31.8 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 31.844/32.645/33.678/0.732 ms


nslookup google.com or dig google.com: Is the DNS working?

Check output
;; Got recursion not available from 172.18.176.1
Server:         172.18.176.1
Address:        172.18.176.1#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.154.101
Name:   google.com
Address: 142.250.154.113
Name:   google.com
Address: 142.250.154.100
Name:   google.com
Address: 142.250.154.138
Name:   google.com
Address: 142.250.154.139
Name:   google.com
Address: 142.250.154.102
;; Got recursion not available from 172.18.176.1
Name:   google.com
Address: 2a00:1450:4001:c0f::8b
Name:   google.com
Address: 2a00:1450:4001:c0f::65
Name:   google.com
Address: 2a00:1450:4001:c0f::64
Name:   google.com
Address: 2a00:1450:4001:c0f::71
 
dig google.com
Check output 
; <<>> DiG 9.20.24-1ubuntu0.5-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 6931
;; flags: qr rd ad; QUERY: 1, ANSWER: 6, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

ss -tln : which server are listening on my machine

Check output
State                      Recv-Q                     Send-Q                                         Local Address:Port                                         Peer Address:Port
LISTEN                     0                          511                                                  0.0.0.0:80                                                0.0.0.0:*
LISTEN                     0                          4096                                              127.0.0.54:53                                                0.0.0.0:*
LISTEN                     0                          4096                                           127.0.0.53%lo:53                                                0.0.0.0:*
LISTEN                     0                          511                                                     [::]:80                                                   [::]:*

Bad Results 

ip a:
Bad result:No ip address is assigned to the network interface

Ping -c 4 google.com: Computer won't be able to reach the destination on the internet.

nslookup google.com/dig google.com: The computer can not find the IP address of the website because the DNS isn't working 

ss -tln: No services are listening 
