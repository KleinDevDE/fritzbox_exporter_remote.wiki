The exporter was original written by [ndecker](https://github.com/ndecker), you can found it [here](https://github.com/ndecker/fritzbox_exporter).  
My tutorial uses the fork from [sberk42](https://github.com/sberk42), you can found it [here](https://github.com/sberk42/fritzbox_exporter/).  


***


## 1. Files
1. Copy the Contents of `server/` on your server to `/opt/fritzbox_exporter`
   1. Otherwise the configuration files are missing and the container wont start, because this repo is hard-coded to `/opt/fritzbox_exporter`
2. Copy the `.env.sample` to `.env` and fill the required fields.  

## 2. .env File  
1. Copy the `.env.sample` to `.env`
2. Edit the variables  

| name | example | Description |
|---|---|---|
| GATEWAY_URL | "http://XYXYX.myfritz.net:7002" | The URL where your FRITZ!Box is reachable from your server |
| USERNAME | "fritzbox_exporter" | The username of your FRITZ!Box user. I recommend to create a new one. |
| PASSWORD | "XYXYXYXY" | The password of the user you provided. |
| LISTEN_ADDRESS | 0.0.0.0:9042 | The IP and port where the exporter should be listen on (It must be reachable for Prometheus) |


## 3. Metrics configuration  
If you're having an FRITZ!Box Cable (not DSL), then you need to replace the data/metrics-lua.json with the data/metrics-lua_cable.json


## 4. First start  
At the first start, a script will install nginx inside the exporter docker.  
This is needed because the URL "fritz.box" is hard-coded in the exporter.  
To make the requests to "fritz.box" work anyway, there is a hosts entry with `127.0.0.1 fritz.box` and 2 reverse proxies which listen to the domain `fritz.box` and forward the request to the GATEWAY_URL.  

I recommend to start de container attached (without the `-d` option), to make sure the installation does not fail.  
After the script is finished and the exporter itself is startet,  
you can stop the Container by pressing `STRC + C` once, it will stop gracefully.  

## 5. Regular start  
After all, you can simply start the container with `docker-compose up-d`.  
Now this container will run 24/7, also it will be started at server reboot.  