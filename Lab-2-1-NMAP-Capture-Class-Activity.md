
Make sure Wireshark is open and monitoring the same connection as your kali machine.  

On a kali box use  _fping -c (number of packets) -g (generates list of hosts) [ip address of server]_ 
 
---

Default nmap scan:  

_nmap [ip]_ -- shows all connection types
   
---

TCP nmap scan:  

_nmap -sT [ip address]_ -- shows only tcp connections 
 
---

FIN nmap scan:  
_nmap -sF [ip address]_ -- shows only tcp connection terminations  
 
---
Steps to [[RDP]]