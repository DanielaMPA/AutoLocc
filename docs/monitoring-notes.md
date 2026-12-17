
# AutoLoc - Monitoring Notes

## 1. Objective

The objective of this implementation is to introduce
application monitoring into the AutoLoc vehicle rental
management system.

Monitoring allows developers to observe application
performance, resource consumption, availability, and
HTTP activity.

## 2. Technologies

The monitoring system uses the following technologies:

- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana
- Docker and Docker Compose

## 3. Monitoring Architecture

Spring Boot Actuator exposes application health
information and operational metrics.

Micrometer collects and converts application metrics
into a format compatible with Prometheus.

Prometheus retrieves metrics every five seconds from:

http://host.docker.internal:8080/actuator/prometheus

Grafana connects to Prometheus as a data source and
displays the collected information through a dashboard.

The monitoring architecture follows this workflow:

AutoLoc → Actuator/Micrometer → Prometheus → Grafana

## 4. Service Configuration

| Service | Port |
|---|---|
| Spring Boot Application | 8080 |
| MySQL | 3306 |
| Prometheus | 9090 |
| Grafana | 3000 |

Prometheus and Grafana are executed as Docker containers
using Docker Compose.

## 5. Actuator Endpoints

The following endpoints are exposed:

- /actuator/health
- /actuator/prometheus

The health endpoint provides information about the
application status and database connectivity.

The Prometheus endpoint exposes application metrics
for monitoring purposes.

Spring Security was configured to allow access to these
two endpoints in the local development environment,
while maintaining authentication and role-based
authorization for protected API endpoints.

For production environments, monitoring endpoints
should be restricted to authorized monitoring services.

## 6. Grafana Dashboard

A dashboard named "AutoLoc - Application Monitoring"
was created with four panels.

### 6.1 JVM Memory Usage

PromQL query:

    jvm_memory_used_bytes

Displays heap and non-heap memory consumption of the
Java Virtual Machine.

Visualization: Time series.
Unit: Bytes (IEC).

### 6.2 CPU Usage

PromQL query:

    process_cpu_usage

Displays CPU utilization by the Java application process.

Visualization: Time series.
Unit: Percent (0.0-1.0).

### 6.3 HTTP Request Rate

PromQL query:

    sum(rate(http_server_requests_seconds_count[1m]))

Displays the rate of HTTP requests received by the
application per second, including monitoring requests.

Visualization: Time series.
Unit: Requests per second.

### 6.4 JVM Live Threads

PromQL query:

    jvm_threads_live_threads

Displays the number of live threads within the Java
Virtual Machine.

Visualization: Time series.
Unit: Thread count.

## 7. Issues Encountered and Solutions

### 7.1 Docker Compose Configuration

An initial Docker Compose validation error occurred
because the services section was incorrectly nested.

The YAML indentation and structure were corrected,
allowing both containers to start successfully.

### 7.2 Prometheus HTTP 403 Error

Prometheus initially received an HTTP 403 Forbidden
response when attempting to retrieve application metrics.

The Spring Security configuration was updated to allow
access to the health and Prometheus endpoints.

### 7.3 Port Conflict

A conflict occurred because Jenkins was also using
port 8080.

Jenkins was stopped because it was not required for
this implementation.

The duplicate server.port declarations in
application.properties were corrected, and AutoLoc
was configured to run on port 8080.

After these corrections, Prometheus successfully
collected application metrics and displayed the target
status as UP.

## 8. Validation and Results

The monitoring implementation was validated by:

- Checking the Actuator health endpoint.
- Verifying the availability of Prometheus metrics.
- Confirming that the Prometheus target was UP.
- Successfully connecting Grafana to Prometheus.
- Creating four functional monitoring panels.

During the observed monitoring period, the application
displayed approximately 24 live JVM threads, low CPU
utilization, and a baseline HTTP request rate of
0.2 requests per second.

The baseline request rate is consistent with the
five-second Prometheus scraping interval.

## 9. Conclusion

The AutoLoc application successfully integrates a
functional monitoring infrastructure using Spring Boot
Actuator, Micrometer, Prometheus, and Grafana.

This implementation provides visibility into application
health, performance, memory consumption, CPU utilization,
and HTTP activity.

The monitoring system supports early identification of
operational issues and contributes to the maintainability
and reliability of the application.
