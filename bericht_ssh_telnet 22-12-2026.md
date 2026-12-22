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

