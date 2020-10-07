## Using Metasploit command to show that open ports are saved to database:  

From the msf console, after running a nmap scan, use _services_ to view the open ports. To save this to your database, use 

```  
services [ip you scanned] -o [output path]  
```
---
Since we can see mysql is open on tcp port 3306, we're going to try to find an auxiliary scanner module for MySQL logins. To do so, type:

```
search mysql
```

