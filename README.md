# Java & Spring Boot

These projects explore how backend services handle retries, pass messages between systems, and work with SQL.

## [Device Monitoring](https://github.com/armenaslikyan86/device-monitoring)

What happens when a device sends the same reading twice? This Spring Boot API recognizes a retry of the latest reading and avoids opening a duplicate alert. It saves each new reading and its alert changes in a single transaction.

[Try the API](https://github.com/armenaslikyan86/device-monitoring#try-it-with-curl) · [Read the design notes](https://github.com/armenaslikyan86/device-monitoring/blob/main/docs/architecture.md) · [See the service code](https://github.com/armenaslikyan86/device-monitoring/blob/main/src/main/java/dev/monitoring/service/MonitoringService.java)

## More projects

| Project | What to look for |
| --- | --- |
| [Kafka messaging](https://github.com/armenaslikyan86/kafka_demo) | Follow a message from an HTTP request through a Kafka producer and consumer. |
| [Hibernate and SQL](https://github.com/armenaslikyan86/hibernate_with_custom_sql_function_query) | Register a custom SQL function in Hibernate and call it from JPQL. |
| [Design Data Analyzer](https://github.com/armenaslikyan86/design-data-analyzer) | Extract colors and layout patterns from images with a Python CLI that also runs offline. |
