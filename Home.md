## Requirements
- Raspberry Pi (1/2/3/4/Zero etc.) or another Hardware with Linux installed
- FRITZ!Box
- Server (with docker installed)
- Prometheus
- Grafana

## Installation

#### Reverse-proxy in local network
First, you need to set up the reverse proxy on your local network.  
You can use a Raspberry Pi or other hardware running a Linux (and apt) based operating system.  
If your Linux distribution does not use apt, you need to view the install.sh and make the changes manually.  
See: [Raspberry-Pi](Raspberry-Pi-Installation)  


#### FRITZ!Box
The next step is the configuration within the FRITZ!Box.  
See: [FRITZ!Box](FRITZ!Box-Configuration)  


#### Exporter
In order for Prometheus to retrieve the data, the FRITZ!Box Exporter must of course still be installed.  
See: [Exporter](Exporter-Installation)  


#### Prometheus
And for Prometheus to retrieve the data at all, it still has to get the instruction of a new Scrape job.  
See: [Prometheus](Prometheus-Configuration)  


#### Grafana
Finally, you need to import the Grafana dashboard to view the retrieved data.  
See: [Grafana](Grafana-Configuration)  
