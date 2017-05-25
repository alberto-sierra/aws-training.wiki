## CloudFront

### General

* amazon's Content Delivery Network service (CDN)
* objects are cached for the time in the file TTL
* edge locations are read/write
* cache can be cleared on demand (charged)
* access can be restricted with signed URLs or cookies
* access can be geo-restricted (white/black)
* to delete a distribution, it needs to be disabled

### Key terms

* **Edge Location**: where content will be cached, different from AWS region/availability zone
* **Origin**: source of the files the CDN will distribute (S3 bucket, EC2 instance, ELB, Route53)
* **Distribution**: the name given to the CDN
* **Delivery method**
    * Web: live streaming, static or dynamic content via http/https
    * RTMP: Streaming via Adobe Flash Media Server protocol
