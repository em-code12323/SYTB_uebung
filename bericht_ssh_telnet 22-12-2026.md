# Uebung 4.1(telnet und SSH Services)
```sh
(kali㉿kali)-[~]
└─$ ps
    PID TTY          TIME CMD
   1833 pts/0    00:00:05 zsh
  16949 pts/0    00:00:00 ps
```
danach wurde der Befehl netstat verwendet 

```
kali㉿kali)-[~]
└─$ netstat 
Active Internet connections (w/o servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
udp        0      0 192.168.12.51:bootpc    192.168.100.21:bootps   ESTABLISHED
Active UNIX domain sockets (w/o servers)
Proto RefCnt Flags       Type       State         I-Node   Path
unix  3      [ ]         STREAM     CONNECTED     11668    /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     6837     /run/systemd/journal/stdout
unix  3      [ ]         STREAM     CONNECTED     10822    /run/user/1000/pipewire-0
unix  3      [ ]         STREAM     CONNECTED     8699     /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     7884     
unix  3      [ ]         STREAM     CONNECTED     11461    /run/user/1000/at-spi/bus_0
unix  3      [ ]         STREAM     CONNECTED     11335    /run/dbus/system_bus_socket
unix  3      [ ]         STREAM     CONNECTED     12388    
unix  2      [ ]         DGRAM      CONNECTED     1929     
unix  3      [ ]         STREAM     CONNECTED     10911    

```
Nachdem wurde der befehl inetd benutzt 


???? 



Uebung 2(telnet test)
Telnet war nicht installiert.
Wurde mit sudo apt-get install telnet installiert.
```
(kali㉿kali)-[~]
└─$ apt-get install telnetd

```

sieht wie folgt aus:
```
─(kali㉿kali)-[~]
└─$ telnet                 
telnet> quit
                                                                             
┌──(kali㉿kali)-[~]
└─$ 
```
teste connectivity zu einem port.
```
──(kali㉿kali)-[~]
└─$ telnet info.cern.ch 80
Trying 188.184.67.127...
Connected to info.cern.ch.
Escape character is '^]'.

```
GET /hypertext/WWW/TheProject.html HTTP/1.1

```
─(kali㉿kali)-[~]
└─$ telnet info.cern.ch 80                     
Trying 188.184.67.127...
Connected to info.cern.ch.
Escape character is '^]'.
^[[A^[[A^[[B^[[B
HTTP/1.1 400 Bad Request
Date: Tue, 22 Dec 2026 07:49:27 GMT
Server: Apache
Content-Length: 226
Connection: close
Content-Type: text/html; charset=iso-8859-1

<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>400 Bad Request</title>
</head><body>
<h1>Bad Request</h1>
<p>Your browser sent a request that this server could not understand.<br />
</p>
</body></html>
Connection closed by foreign host.
```

Uebung 4.3(telnet login)

```
passwd: password updated successfully
Changing the user information for alice
Enter the new value, or press ENTER for the default
Full Name []:
Room Number []:
Work Phone [ ]:
Home Phone [ ] :
Other []:
Is the information correct? [y/N]
Changing the user information for alice
Enter the new value, or press ENTER for the default
Full Name [] :
Room Number []:
Work Phone [ ] :
Home Phone [ ] :
Other []:
```

```
msfadmin@metasploitable:"$ su alice
Password :
alice@metasploitable: /home/msfadmin$ id alice
uid=1003(alice) gid=1003(alice) groups=1003(alice)
alice@metasploitable: /home/msfadmin$ id
uid=1003(alice) gid=1003(alice) groups=1003(alice)
alice@metasploitable: /home/msfadmin$ whoami
alice
alice@metasploitable : /home/msfadmin$ pwd
/home/msfadmin
alice@metasploitable: /home/msfadmin$ exit

exit
msfadmin@metasploitable :~ $
```


metasploit verbindung mittels kali 
```
──(kali㉿kali)-[~]
└─$ telnet 192.168.12.52  
Trying 192.168.12.52...
Connected to 192.168.12.52.
Escape character is '^]'.
                _                  _       _ _        _     _      ____  
 _ __ ___   ___| |_ __ _ ___ _ __ | | ___ (_) |_ __ _| |__ | | ___|___ \ 
| '_ ` _ \ / _ \ __/ _` / __| '_ \| |/ _ \| | __/ _` | '_ \| |/ _ \ __) |
| | | | | |  __/ || (_| \__ \ |_) | | (_) | | || (_| | |_) | |  __// __/ 
|_| |_| |_|\___|\__\__,_|___/ .__/|_|\___/|_|\__\__,_|_.__/|_|\___|_____|
                            |_|                                          


Warning: Never expose this VM to an untrusted network!

Contact: msfdev[at]metasploit.com

Login with msfadmin/msfadmin to get started


metasploitable login: msfadmin
Password: 
Last login: Tue Dec 22 02:57:37 EST 2026 on tty1
Linux metasploitable 2.6.24-16-server #1 SMP Thu Apr 10 13:58:00 UTC 2008 i686

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To access official Ubuntu documentation, please visit:
http://help.ubuntu.com/
No mail.
msfadmin@metasploitable:~$ 
```
Uebung 4.4(nmap für telnet)
nmap hacking 

```
(kali㉿kali)-[~]
└─$ nmap -p 23 192.168.12.52
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-22 03:15 EST
Nmap scan report for 192.168.12.52
Host is up (0.00058s latency).

PORT   STATE SERVICE
23/tcp open  telnet
MAC Address: 00:0C:29:CE:22:81 (VMware)

Nmap done: 1 IP address (1 host up) scanned in 0.21 seconds
                           
```

kali㉿kali)-[~]
└─$ nmap 192.168.12.52/16   
Starting Nmap 7.95 ( https://nmap.org ) at 2026-12-22 03:23 EST
Stats: 0:00:05 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 0.20% done
Stats: 0:00:46 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 6.40% done; ETC: 03:35 (0:11:13 remaining)
Stats: 0:00:46 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 7.06% done; ETC: 03:34 (0:10:18 remaining)
Stats: 0:00:48 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 10.81% done; ETC: 03:30 (0:06:36 remaining)
Stats: 0:00:48 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 12.21% done; ETC: 03:29 (0:05:45 remaining)
Stats: 0:00:48 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 13.05% done; ETC: 03:29 (0:05:20 remaining)
Stats: 0:00:48 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 13.77% done; ETC: 03:29 (0:05:07 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 14.47% done; ETC: 03:29 (0:04:50 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 15.15% done; ETC: 03:28 (0:04:34 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 15.83% done; ETC: 03:28 (0:04:21 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 16.59% done; ETC: 03:28 (0:04:06 remaining)
Stats: 0:00:49 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 17.66% done; ETC: 03:28 (0:03:53 remaining)
Stats: 0:00:50 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 18.62% done; ETC: 03:27 (0:03:39 remaining)
Stats: 0:00:50 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 19.75% done; ETC: 03:27 (0:03:23 remaining)
Stats: 0:00:51 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 21.45% done; ETC: 03:27 (0:03:07 remaining)
Stats: 0:00:51 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 22.08% done; ETC: 03:27 (0:03:00 remaining)
Stats: 0:00:51 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 22.77% done; ETC: 03:27 (0:02:53 remaining)
Stats: 0:00:51 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 23.47% done; ETC: 03:27 (0:02:46 remaining)
Stats: 0:00:51 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 24.32% done; ETC: 03:27 (0:02:42 remaining)
Stats: 0:00:52 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 25.15% done; ETC: 03:26 (0:02:35 remaining)
Stats: 0:00:52 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 25.95% done; ETC: 03:26 (0:02:28 remaining)
Stats: 0:00:52 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 26.72% done; ETC: 03:26 (0:02:23 remaining)
Stats: 0:00:52 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 27.43% done; ETC: 03:26 (0:02:20 remaining)
Stats: 0:00:52 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 28.10% done; ETC: 03:26 (0:02:16 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 28.80% done; ETC: 03:26 (0:02:11 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 29.36% done; ETC: 03:26 (0:02:08 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 30.02% done; ETC: 03:26 (0:02:04 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 30.76% done; ETC: 03:26 (0:01:59 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 31.49% done; ETC: 03:26 (0:01:57 remaining)
Stats: 0:00:53 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 32.15% done; ETC: 03:26 (0:01:54 remaining)
Stats: 0:00:54 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 32.79% done; ETC: 03:26 (0:01:51 remaining)
Stats: 0:00:54 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 33.57% done; ETC: 03:26 (0:01:47 remaining)
Stats: 0:00:54 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 34.48% done; ETC: 03:26 (0:01:43 remaining)
Stats: 0:00:54 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 35.24% done; ETC: 03:26 (0:01:41 remaining)
Stats: 0:00:54 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 35.97% done; ETC: 03:25 (0:01:38 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 37.78% done; ETC: 03:25 (0:01:31 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.04% done; ETC: 03:25 (0:01:30 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.18% done; ETC: 03:25 (0:01:29 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.44% done; ETC: 03:25 (0:01:28 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.57% done; ETC: 03:25 (0:01:28 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.83% done; ETC: 03:25 (0:01:27 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 38.97% done; ETC: 03:25 (0:01:28 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 39.24% done; ETC: 03:25 (0:01:27 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 39.37% done; ETC: 03:25 (0:01:26 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 39.64% done; ETC: 03:25 (0:01:25 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 39.77% done; ETC: 03:25 (0:01:25 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.03% done; ETC: 03:25 (0:01:24 remaining)
Stats: 0:00:55 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.17% done; ETC: 03:25 (0:01:23 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.43% done; ETC: 03:25 (0:01:23 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.57% done; ETC: 03:25 (0:01:22 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.84% done; ETC: 03:25 (0:01:21 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 40.98% done; ETC: 03:25 (0:01:21 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 41.23% done; ETC: 03:25 (0:01:20 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 41.38% done; ETC: 03:25 (0:01:19 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 41.63% done; ETC: 03:25 (0:01:19 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 41.77% done; ETC: 03:25 (0:01:18 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.03% done; ETC: 03:25 (0:01:17 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.18% done; ETC: 03:25 (0:01:17 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.43% done; ETC: 03:25 (0:01:16 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.56% done; ETC: 03:25 (0:01:16 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.77% done; ETC: 03:25 (0:01:15 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 42.96% done; ETC: 03:25 (0:01:16 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 43.18% done; ETC: 03:25 (0:01:15 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 43.36% done; ETC: 03:25 (0:01:14 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 43.55% done; ETC: 03:25 (0:01:14 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 43.76% done; ETC: 03:25 (0:01:13 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 43.95% done; ETC: 03:25 (0:01:13 remaining)
Stats: 0:00:56 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 44.16% done; ETC: 03:25 (0:01:12 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 44.31% done; ETC: 03:25 (0:01:12 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 44.54% done; ETC: 03:25 (0:01:11 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 44.72% done; ETC: 03:25 (0:01:10 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 44.98% done; ETC: 03:25 (0:01:10 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 45.14% done; ETC: 03:25 (0:01:09 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 45.39% done; ETC: 03:25 (0:01:09 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 45.55% done; ETC: 03:25 (0:01:08 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 45.80% done; ETC: 03:25 (0:01:07 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 45.95% done; ETC: 03:25 (0:01:07 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 46.21% done; ETC: 03:25 (0:01:06 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 46.36% done; ETC: 03:25 (0:01:06 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 46.62% done; ETC: 03:25 (0:01:05 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 46.77% done; ETC: 03:25 (0:01:05 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 47.03% done; ETC: 03:25 (0:01:05 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 47.18% done; ETC: 03:25 (0:01:05 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 47.43% done; ETC: 03:25 (0:01:04 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 47.59% done; ETC: 03:25 (0:01:04 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 47.84% done; ETC: 03:25 (0:01:03 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 48.00% done; ETC: 03:25 (0:01:03 remaining)
Stats: 0:00:57 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 48.25% done; ETC: 03:25 (0:01:02 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 48.40% done; ETC: 03:25 (0:01:02 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 48.66% done; ETC: 03:25 (0:01:01 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 48.81% done; ETC: 03:25 (0:01:01 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 49.07% done; ETC: 03:25 (0:01:00 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 49.22% done; ETC: 03:25 (0:01:00 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 49.48% done; ETC: 03:25 (0:00:59 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 49.62% done; ETC: 03:25 (0:00:59 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 49.89% done; ETC: 03:25 (0:00:58 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 50.02% done; ETC: 03:25 (0:00:58 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 50.30% done; ETC: 03:25 (0:00:57 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 50.44% done; ETC: 03:25 (0:00:57 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 50.72% done; ETC: 03:25 (0:00:56 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 50.85% done; ETC: 03:25 (0:00:56 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 51.11% done; ETC: 03:25 (0:00:56 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 51.27% done; ETC: 03:25 (0:00:56 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 51.49% done; ETC: 03:25 (0:00:56 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 51.66% done; ETC: 03:25 (0:00:55 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 51.90% done; ETC: 03:25 (0:00:55 remaining)
Stats: 0:00:58 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 52.10% done; ETC: 03:25 (0:00:54 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 52.32% done; ETC: 03:25 (0:00:54 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 52.49% done; ETC: 03:25 (0:00:53 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 52.64% done; ETC: 03:25 (0:00:53 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 52.87% done; ETC: 03:25 (0:00:53 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 53.06% done; ETC: 03:25 (0:00:52 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 3072 undergoing Ping Scan
Ping Scan Timing: About 53.29% done; ETC: 03:25 (0:00:52 remaining)
Stats: 0:00:59 elapsed; 0 hosts completed (0 up), 


