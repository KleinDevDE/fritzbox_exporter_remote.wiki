## My docker container is continuously restarting  
Check the logs of the container, you can do this with `docker logs fritzbox_exporter`.  
Maybe it's self-explaining, otherwise you can create an issue.  


## SAOPFault: UPnPError 401
For errors like `level=warning msg="can not collect metrics: GetInfo: SAOPFault: UPnPError 401 (Invalid Action)"`  
You need to check your metrics.json and metrics-lua.json, there could be some metrics which your FRITZ!Box doesnt support.  
Otherwise you need to create a ticket at the repository of the exporter itself, because I didn't worked at the project.  
See: https://github.com/sberk42/fritzbox_exporter/issues