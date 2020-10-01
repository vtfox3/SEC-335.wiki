### Penetration Testing vs. Vulnerability Assessment:  
#### 1. Penetration testing:
  *  Identifies and exploits vulnerabilities
  *  Used to properly identify and *fix* vulnerabilities
#### 2. Vulnerability Assessment:  
  *  Identifies potential vulnerabilities -- does not exploit
  *  Find and fix vulnerabilities before others can find them

---
  
### Penetration Testing definition:
_Ethical Hacking/ Penetration testing a legal, authorized attempt to exploit and access computer systems and bring to light the vulnerabilities that enabled the hacker to do so in hopes of making the system more secure._ 
### Penetration testing: 
* There are 2 main types of Penetration tests, consisting of [[Black-box]] and [[White-box]] tests.  
* [[Motivation]], [[Authorization]], and [[Intent]] separate White Hat and Black Hat hackers.  

---

### Rules of Engagement (ROE) for Pen Testers  
Both the PT and the Organization sign a contract clearly stating the boundaries of the test, and the organization will closely monitor the test in order to ensure the safety of the tester and its employees.

---

### Cyber-Attack Method:  
1. [[Reconnaissance]]
2. [[Probe]]
3. [[Exploit]]

---

### Active vs Passive Recon
Active Recon:
* Interacting directly with targets  

Passive Recon:
* Not interacting with the targets directly
* Uses information from the internet

---

### Passive Recon Tools:
1. Theharvester
2. Netcraft
3. Metagoofil  
[[Assignment 1-2: Passive Recon Tools]] -- Info on how to use these three tools

---

### Scanning Goals:
* Searching for systems and applications to target during the probe phase of the Pen-Test Method
  * Find live hosts on the network (try pinging [ICMP] or TCP/UDP scans) 
    * Pinging uses the Internet Control Message Protocol 
    * This allows you to determine whether a host is up/ and - or connected to the network correctly. 
    * Ping sweeps identify live hosts across an entire network.
  * Finding open ports using TCP/UDP port scans
    * using NMAP will show all ports currently open on the system
    * This is significantly slower than ICMP
    * [[NMAP Default Scan]]
    * [[NMAP SYN Scan]]
    * [[Other NMAP Scan types]]
  * Gather Firewall information
### How to use NMAP: [[Lab 3 1 NMAP Script Engine]] + [[Lab 2 2 NMAP timing and Port Options]]
