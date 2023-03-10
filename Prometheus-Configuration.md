## 1. Setting up the `prometheus.yml` configuration
Insert the following code block to the `scrape_configs` section at the end.  
You need to replace the `123.123.123.123` with the IP, where the Exporter is reachable.  
Normally you can simply use `127.0.0.1` for this.  
```yaml
  - job_name: fritzbox_exporter
    scrape_interval: 60s
    static_configs:
    - targets: ['123.123.123.123:9042']
```

## 2. Reloading Prometheus  
If you have the Admin-Web-API enabled, you can simply run following command to reload the configuration:  
`curl -X POST -g 'http://localhost:9090/-/reload'`  
(If you enabled BasicAuth, you also need to pass the Credentials with `-u "<user>:<password>`  

Otherwise you can simply restart Prometheus.