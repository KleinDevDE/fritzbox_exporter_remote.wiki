Here you can see a small graph, which tries to show the functionality of this repository graphically.  
  
We need a total of 2 reverse proxy servers,  
one reacts within the Exporter container on "http://fritz.box/" and forwards the request to the external FRITZ!Box.  
The other reverse proxy listens on port 7001 and 7002 by means of a port share, which sends the request internally to the FRITZ!Box.  

Since the TR-064 and UPnP information can only be accessed from the home network,  
this constellation is unfortunately necessary if you have your FRITZ!Box Exporter and/or Prometheus instance outside.  

![Fritzbox_exporter_Design](https://user-images.githubusercontent.com/13904220/224479918-7e8c435c-5548-4970-9ef9-66a46d9b7b81.png)
