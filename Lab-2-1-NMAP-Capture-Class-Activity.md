1. In Kali - use fping to find any live hosts on the 192.168.7.0/24 network (use the -g switch).  Inspect the packets, what is the layer 4 protocol used?    What was the "Type" for the requests (from your system)?  What was the Type or Types of the response (from the server?  
---
2. NMAP default scan - run a default nmap scan against the server IP 192.168.4.243 .  
---
* Did you see any ping packets?  How do they compare to fping  
* Did your system try TCP connections to the server?  What ports? What flags were set?  
* Did you see a response from the server on port 80?  
3.  Perform the same scan using a TCP Connect scan type.  Examine the capture for port 80- any differences in the capture file?  
---
4. Perform a FIN scan against the same server.  What is different about this scan? What results do you get.  







---
Steps to [[RDP]]