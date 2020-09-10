Dig syntax  
  
* dig -t [type] [website] 
* ex: *dig -t ns vermontcoffeecompany.com*
  
* dig soa website.com -- will display the start of authority server
* ex: *dig soa vermontcoffeecompany.com*
  
* dig @[soa nameserver name] -t axfr zonetransfer.me -- specifies the nameserver to target for the zonetransfer (which is the axfr type) and passes it to a site specifically designed to do zone transfers.
