## List of scan types used:  
1. Nmap -sT -tcp scan  
2. Nmap -sA -ack scan  
3. Nmap -sF -fin scan  
4. Nmap -F - fast scan  
5. Nmap -sU - udp scan  
6. Nmap -sN - null scan sets headers to null. Is effective on non-windows machines  
7. Nmap -sX -xmas scan turns on certain flags is not recognized by windows computers 
 
---

_Nmap -iL_ allows you to create a list of IPs using your text editor of choice and import them and be run with Nmap.  

Steps:  
1. Create a file (_vi [filename]_)
2. Add target IPs to that file
3. _nmap -iL *filename*_

---

OS Scan:
_Nmap -O_ will call for a fingerprint test on the operating system.  
--osscan-limit will narrow search to promising targets only  
--max-os-tries will allow you to customize the number of attempts nmap takes at detecting the operating system, anything less than 4 will shorten scan time.  

---

_nmap -sV_ shows service / version information  
-p allows user to specify specific ports, lists of ports separated by commas, or ranges of ports using a hyphen  