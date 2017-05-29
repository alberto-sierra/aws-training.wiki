## Elastic Load Balancing (ELB)

* the state of instance monitored by ELB can be:
  * `InService`
  * `OutOfService`
* ELBs use DNS addressing, the public IP is dynamic

### Feature Comparison
| Feature  | Classic LB | Application LB
| :--- | :---: | :---:
| Supported Protocols | HTTP, HTTPS, TCP, SSL | HTTP, HTTPS, HTTP/2, WebSockets
| Supported Platforms | EC2-Classic, EC2-VPC | 	EC2-VPC
| Sticky Sessions (cookies) | Yes | Yes
| Back-end Server Authentication | Yes | No
| Idle Connection Timeout | Yes | Yes
| Connection Draining | Yes | Yes
| Cross-zone Load Balancing* | Yes | Always Enabled
| Health Checks | Yes | Enhanced
| Cloudwatch Metrics | Yes | Enhanced
| Access Logs | Yes | Enhanced
| Path-based Routing | No | Yes
| Dynamic Ports | No | Yes
| Deletion Protection | No | Yes
| Request Tracing | No | Yes
| IPv6 in VPC | No | Yes
| AWS WAF | No | Yes
| Host-based Routing | No | Yes
| Path-based Routing | No | Yes

\* Cross-zone load balancing is always enabled for an Application Load Balancer. For a Classic Load Balancer, it is disabled by default, but can be enabled and disabled as needed.

* What TCP ports can I load balance?
You can perform load balancing for the following TCP ports:
    * [EC2-VPC] 1-65535
    * [EC2-Classic] 25, 80, 443, 465, 587, 1024-65535
