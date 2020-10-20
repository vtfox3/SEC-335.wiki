## Getting started with Nessus:  
1. Open Kali terminal:  ```student@kali:/$ _sudo etc/init.d/nessusd start_```  (from root directory)
2. In browser, _https://localhost:8834_  
---
## Making Policies:  
1. In the left-hand tool bar, select "Policies", in the top right choose "New Policy", then "Advanced Scan"  
2. Under "Discovery" (again on the left tool bar), select "host discovery" and uncheck "Test local nessus host"  
3. Choose "Plugins" tab and uncheck every single Local Security Check plugin
4. Save policy
---
## Scanning:
1. Under "Scans", choose New Scan and select User Defined Policy, choosing your custom scan policy
2. Input specific targets or entire networks you wish to scan under the target section
3. Launch the scan, it will take some time
---
## Filtering Results:
1. When the scan is complete, choose the Vulnerabilities tab
2. Select the Filter option, to filter by vulnerability severity, choose the dropdown that says "all" and change to "any"
3. Select parameters you wish to filter to