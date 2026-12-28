## simple microservice example based on spring boot. and its setup/deployment requirement

ELK Stack stands for:

E = Elasticsearch
L = Logstash
K = Kibana

It's one of the most popular centralized logging platforms used with Spring Boot microservices.

Why do microservices need ELK?

Suppose you have:

employee-service
order-service
payment-service
notification-service


Each service runs on different servers/pods.

Without centralized logging:

Server A -> employee logs
Server B -> order logs
Server C -> payment logs


When an issue occurs, you must manually check logs on multiple servers.

With ELK:

All Services
      |
      v
 Logstash
      |
      v
 Elasticsearch
      |
      v
    Kibana


All logs end up in one searchable location.

Components
1. Elasticsearch

A distributed search engine.

Stores logs as documents.

Example log:

{
  "timestamp":"2026-12-08T10:20:15",
  "service":"employee-service",
  "level":"ERROR",
  "message":"Database connection failed"
}


Allows searching:

service=employee-service

level=ERROR

last 24 hours


Very fast even with millions of log records.

2. Logstash

Log collector and processor.

Receives logs from applications and transforms them.

Example:

Spring Boot Log
        |
        v
    Logstash
        |
        v
 Elasticsearch


Can parse:

2026-12-08 ERROR User not found


into

{
  "timestamp":"2026-12-08",
  "level":"ERROR",
  "message":"User not found"
}

3. Kibana

Web UI for viewing logs.

Typical Kibana dashboard:

+------------------------------------+
| Error Count                        |
+------------------------------------+

+------------------------------------+
| Top Services By Errors             |
+------------------------------------+

+------------------------------------+
| Search Logs                        |
+------------------------------------+


Useful queries:

service:"employee-service"

level:"ERROR"

userId:"12345"

Spring Boot Integration

Add logging:

private static final Logger logger =
        LoggerFactory.getLogger(EmployeeService.class);

logger.info("Employee created: {}", id);

logger.error("Database connection failed");


Spring Boot creates logs:

2026-12-08 10:20:15 INFO Employee created: 1001


These are shipped to ELK.

Modern Alternative: EFK Stack

In Kubernetes environments, EFK is often used instead of ELK.

E = Elasticsearch
F = Fluentd or Fluent Bit
K = Kibana


Why replace Logstash?

Lower memory usage
Faster
Cloud-native
Better Kubernetes integration

Architecture:

Pods
 |
 v
Fluent Bit
 |
 v
Elasticsearch
 |
 v
Kibana

Microsoft/Azure Equivalent

If your Spring Boot microservices run in Azure, many teams use:

Spring Boot
     |
     v
Application Insights
     |
     v
Azure Monitor
     |
     v
Log Analytics


instead of managing ELK themselves.

Benefits:

No Elasticsearch cluster maintenance
Distributed tracing
Dependency tracking
Metrics
Alerts
Typical Production Logging Stack

For a Spring Boot microservice today:

Spring Boot
    |
SLF4J
    |
Logback
    |
Fluent Bit
    |
Elasticsearch
    |
Kibana


or in Azure:

Spring Boot
    |
Application Insights SDK
    |
Azure Monitor

Related concepts you'll encounter
Concept	Purpose
SLF4J	Logging API used in code
Logback	Default Spring Boot logging implementation
MDC	Correlation IDs across requests
ELK/EFK	Centralized logging
Prometheus	Metrics collection
Grafana	Metrics dashboards
OpenTelemetry	Distributed tracing
Jaeger/Zipkin	Trace visualization

For modern Spring Boot microservices, the common observability stack is:

Logs      -> ELK / Azure Monitor
Metrics   -> Prometheus + Grafana
Tracing   -> OpenTelemetry + Jaeger


Together these three pillars are called observability.
