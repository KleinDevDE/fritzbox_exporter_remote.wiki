## Some Widgets only displaying "N/A"
![image](https://user-images.githubusercontent.com/13904220/224448785-9f67373c-5163-4ea7-8648-04701b8d12d8.png)  
The reason for this could be too high a time window.  
Prometheus has a fixed limit how many entries are transmitted with one request.  
If this limit is reached, data arrives incomplete or sometimes not at all.  
In this case you have to set the time window lower.  

## Uptime not showing  
![image](https://user-images.githubusercontent.com/13904220/224449259-9c7327ab-a96a-46d3-b302-03552f5519ab.png)  
For example, if you get your Internet via cable (and not DSL), this problem is very likely to occur.  
In this case you need to change the query of this widget.  
1. Click on "FritzBox Uptime"
2. Click on "Edit"
3. Replace `min(fritz_uptime_seconds_total{friendly_name="$device"}) without(softwareversion)` with `gateway_uptime_seconds`    

## Connection Type in "Network Devices" displayed as "802" 
![image](https://user-images.githubusercontent.com/13904220/224450151-bf455480-0899-4e87-848a-92ca95e90c87.png)   
In this case, you need to modify the value-mapping of this pane.  
1. Click on "Network Devices"
2. Click on "Edit"
3. In the right sidebar, go to "Value mappings"
4. Click on "Edit value mappings"
5. Change `802` to `802.11`

## DSL Link Status = N/A  
![image](https://user-images.githubusercontent.com/13904220/224450580-44da0b79-aa95-44ad-82e4-d09b8e77a6b9.png)  
If you get your Internet via cable (and not DSL), this is the reason.  
This dashboard tries to query the connection data of a DSL connection, which logically does not exist.  
To solve this problem, you need to modify the query.  
1. Click on "DSL Link Status"
2. Click on "Edit"
3. Replace `fritz_wan_phys_link_status{friendly_name="Fritz!Box"}` with `gateway_connection_status{interface="Cable",connection="Physical Link"}`
4. If you want, change the title. To do this, click in the right sidebar on "Panel options", there you can change the title.

## Bandwith Graph - Bandwith Axe not going up to the maximum  
![image](https://user-images.githubusercontent.com/13904220/224451084-221d7b8f-4b8d-4c7a-af98-4607b5073787.png)  
The left axis, which represents the bandwidth, has a maximum value.  
Unfortunately, I cannot say why this is the case.  
You must follow these 4 steps for the Graph "Download Bandwith" and "Upload Bandwith"  
1. Click on "Download Bandwith"/"Upload Bandwith"
2. Click on "Edit"
3. Click "Axes" in the right sidebar.
4. Remove Y-Max from both axes, leave it empty.

