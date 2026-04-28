# Arista Switch Monitoring

This project offers a comprehensive, automated solution for monitoring Arista network devices. The system collects metrics using the **Prometheus SNMP Exporter**, which are then visualized through a **Grafana** interface.

![Dashboard](images/dash.png)

### Key Features:
* **Aggregated Traffic:** Tracking of total switch throughput and error statistics (Discards/Errors).
* **Interface-based Analytics:** Detailed bandwidth (bps) and packet rate (pps) data on a per-port basis.
* **Directional Visualization:** Inbound traffic is displayed in the positive range, while outbound traffic appears in the negative range for better clarity.
* **Hardware Monitoring:** CPU load monitoring with per-core breakdown.

## Installation and Usage

**Docker** and **Docker Compose** must be installed on your system.
* Enable SNMP access on the Arista switch.

```bash
config
snmp-server community public ro
exit
write
```

* Open the ```prometheus.yml``` file and add your switch's IP address to the targets list.
```yaml
static_configs:
  - targets:
    - "<target_ip_address>"
```

* Launch the entire stack with a single command.

```bash
docker-compose up -d
```

* The Grafana dashboard is accessible by default at ```localhost:3000```.

* Default user ```admin```

* Default password ```admin```


Immediately after logging in, Grafana will prompt you to set a new password for the admin account. It is highly recommended to change it right away.