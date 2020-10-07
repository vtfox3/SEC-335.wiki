## Using Metasploit command to show that open ports are saved to database:
from the msf console, after running a nmap scan, use _services_ to view the open ports. To save this to your database, use 
```  
**services [ip you scanned] -o [output path]**  
```