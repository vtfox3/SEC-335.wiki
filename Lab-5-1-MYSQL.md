## Using Metasploit command to show that open ports are saved to database:  

From the _msfconsole_, after running a nmap scan, use _services_ to view the open ports. To save this to your database, use 

```  
services [ip you scanned] -o [output path]  
```
---
Since we can see mysql is open on tcp port 3306, we're going to try to find an auxiliary scanner module for MySQL logins. To do so, type:

```
search mysql
```
---
Now that you've found and decided on a module, to use it type:
```
use [paste scanner name here] 
```
This should bring you into the tool. Type _options_ to see editable settings.  
The settings you're going to want to change are RHOSTS, to do so simply type:
```
set RHOSTS [ip of target]
``` 
