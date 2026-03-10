## Short overview for the topic
The project uses Grafana for monitoring and observability. The monitoring stack collects both application metrics and container logs and sends them to Grafana Cloud. Telemetry collection is performed by Grafana Alloy, which acts as a unified observability agent capable of collecting metrics and logs from the runtime environment. The system relies on Grafana – visualization and dashboards, Prometheus – metrics collection and scraping, Grafana Loki – log aggregation, Grafana Alloy – telemetry collection agent, GitHub Actions – CI/CD pipeline used for deployment. The monitoring stack runs on an Azure Virtual Machine and is deployed automatically through the CI/CD pipeline.

The deployment of the monitoring stack is handled through a GitHub Actions workflow file (_grafana-alloy.yml_), deployment workflow runs on an Ubuntu runner and uses several GitHub Actions for file transfer and remote execution:
- copy docker compose file _docker-compose-grafana.yml_ and config file for alloy _config.alloy_;
- connect to Azure VM via SSH and run several commands for up docker container;

**This workflow should be triggered manually in case of changes in config files (_config.alloy_) or when need to redeploy.**
***
## Secrets and Environments variables for Grafana
Sensitive credentials required for accessing Grafana Cloud are stored as GitHub repository secrets:
- GRAFANA_PROM_USERNAME
- GRAFANA_PROM_PASSWORD
- GRAFANA_LOKI_USERNAME
- GRAFANA_LOKI_PASSWORD
***
## Configuration, Metrics and Logs
Grafana Alloy acts as the central telemetry collector responsible for gathering both metrics and logs from the running services and forwarding them to Grafana Cloud. The behavior of Alloy is defined in the _config.alloy_ configuration file. This file describes how the system discovers services, scrapes metrics, collects logs, enriches telemetry data with labels, and forwards it to remote storage systems.
The configuration used in this project defines two main telemetry pipelines:
- Metrics pipeline, which collects application and system metrics using Prometheus compatible scraping.
- Logs pipeline, which collects logs from Docker containers and forwards them to Grafana Loki.

Both pipelines ultimately send the collected data to Grafana Cloud, where it becomes available for querying and visualization through Grafana dashboards and log exploration tools. 

In the current configuration, Alloy scrapes metrics from the backend service running inside a Docker container. The service exposes metrics using the Spring Boot Actuator Prometheus endpoint, which is available at:
- /actuator/prometheus

The scrape configuration defines the service target and the interval at which metrics are collected. Alloy connects to the backend container on port 8080 and retrieves the metrics exposed by the application.

In addition to application metrics, the system also collects host-level metrics from the virtual machine where the services are running. System metrics are collected using the Unix exporter provided by Prometheus, which is integrated directly into Grafana Alloy.
