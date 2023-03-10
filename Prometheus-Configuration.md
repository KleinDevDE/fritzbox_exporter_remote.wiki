### Setting up the `prometheus.yml` configuration
You need to replace the `123.123.123.123` with the IP, where the Exporter is reachable.  
Normally you can simply use `127.0.0.1` for this.  
```yaml
  - job_name: fritzbox_exporter
    scrape_interval: 60s
    static_configs:
    - targets: ['123.123.123.123:9042']
```

