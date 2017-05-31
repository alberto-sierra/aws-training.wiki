## General
* soft limit of 500 hosted zones and 10000 resource record sets per hosted zone

## Records
* **ALIAS:** a *CNAME*-like record for AWS resources (preferred)
* **apex record**: naked domain name
* Amazon Route 53 currently supports the following DNS record types:
  * A (address record)
  * AAAA (IPv6 address record)
  * CNAME (canonical name record)
  * MX (mail exchange record)
  * NAPTR (name authority pointer record)
  * NS (name server record)
  * PTR (pointer record)
  * SOA (start of authority record)
  * SPF (sender policy framework)
  * SRV (service locator)
  * TXT (text record)
  * ALIAS (AWS Proprietary)

## Policies

### Simple
* Classic round robin DNS

### Weighted (WRR)
* Weighted Round Robin allows you to assign weights to resource record sets in order to specify the frequency with which different responses are served.
* Use case: A/B testing

### Latency (LBR)
* Route 53 will route end users to the AWS region that provides the lowest latency.

### Failover
* DNS Failover consists of two components: health checks and failover.
* **Health checks** are automated requests sent over the Internet to your application to verify that your application is reachable, available, and functional.
* Route 53 only returns answers for resources that are healthy and reachable

### Geolocation
* lets you balance load by directing requests to specific endpoints based on the geographic location from which the request originates.
