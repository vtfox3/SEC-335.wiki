TCP connect scan - completes the three-way handshake
```
nmap -sT
```
UDP scan - if the port probed responds, it's open, if it does not respond it could still be open but filtered by firewall
```
nmap -sU
```
XMAS scan - stealthy scan
```
nmap -sX
```