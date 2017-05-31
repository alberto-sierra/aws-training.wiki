## Available databases

* **RDS** (OLTP)
  * MS SQL
  * MySQL
  * PostgreSQL
  * Oracle
  * Aurora
  * MariaDB
* **DynamoDB** (NoSQL)
* **RedShift** (OLAP)
* **Elasticache** (in-memory caching)
  * memcached
  * redis

### RDS
> Amazon Relational Database Service (Amazon RDS) is a managed service that makes it easy to set up, operate, and scale a relational database in the cloud.

* multi-AZ deployments (fault tolerance and high availability)
* read replicas (except Oracle, MSSQL. maximum 5)
* stripped EBS volumes for high I/O
* on the fly scalability (with maintenance windows)
* MySQL Community Edition 5.5, 5.6 and 5.7.
* MariaDB Server 10.0 and 10.1.
* PostgreSQL 9.3, 9.4, 9.5, and 9.6.
* Oracle Database 11gR2 and 12c.
* Microsoft SQL Server 2008 R2,  2012, 2014 and 2016.
* **billing**
  * DB instance hours (instance class based)
  * Storage (per GB per month)
  * I/O requests per month (for Amazon RDS Magnetic Storage and Amazon Aurora only)
  * Provisioned IOPS per month (for Amazon RDS Provisioned IOPS (SSD) Storage only)
  * Backup Storage
  * Data transfer (internet)
* automated backups
  * daily full + transaction logs (point-in-time recovery)
  * between 7 and 35 days retention
* database snapshots (manual)

### Aurora
> Amazon Aurora is a relational database engine with MySQL-compatibility

* redundancy: up to 2 copies of the data per AZ with minimum 3-AZs (6 copies). replication is bundled into the price.
* replication: up to 15 aurora read-replicas or 5 MySQL read-replicas
* fault-tolerance: up to 2 copies for write availability and 3 copies for read availability
* self-healing: data blocks and disks are continuously scanned for errors and repaired automatically
* storage: starts at 10GB. storage will automatically grow, up to 64 TB, in 10GB increments
* compute capacity: up to 32 vCPUs and 244 GiB Memory
* backups: automated with point-in-time recovery
* snapshots supported
* encryption: at rest and in transit (new DBs only)

### DynamoDB
> fully managed NoSQL database service that provides fast and predictable performance with seamless scalability

* scaling: push-button, on-the-fly without downtime
* stored on SSD storage
* triggers supported
* spread across 3 geographically distinct data centers (cross-region replication)
* data consistency:
  * eventual consistent reads (default)
  * strongly consistent reads (< 1s)
* security: Fine Grained Access Control (FGAC)
* billing: read-throughput and write-throughput by the hour
  * write capacity unit: enables you to perform one write per second for items of up to 1KB.
  * read capacity unit: enables you to perform one strongly consistent read per second (or two eventually consistent reads per second) of items of up to 4KB.

### RedShift
* data warehousing solution
* Columnar Data Storage
* Advanced Compression
* Massively Parallel Processing (MPP) automatically distributes data and query load across all nodes
* Redshift Spectrum: enables you to run queries against exabytes of data in Amazon S3
* configurations:
  * single node (160GB)
  * multi-node cluster
    * leader: connection manager, query routing
    * compute: data storage, query computation, up to 128 nodes
* billing:
  * Compute node hours
  * Backup Storage
  * Data transfer
  * Data scanned (Spectrum)
* encryption: at rest and in transit
* single-AZ deployments
* backups: automatic to S3 with 7 to 35 day retention

### Elasticache
> Amazon ElastiCache is a web service that makes it easy to deploy and run Memcached or Redis protocol-compliant server nodes in the cloud.
ElastiCache can be used to significantly improve latency and throughput for many read-heavy application workloads or compute-intensive workloads

* **memcached**
  * multi-AZ
  * soft limit of 100 nodes per region
  * compatible with DynamoDB, RDS and EC2 database instances
  * node auto-discovery (with cluster client)
* **redis**
  * support master/slave replication
  * protocol-compliant with open-source redis
  * multi-AZ and failover
  * supports read replicas for failure handling and read scalability (maximum 5)






## Backups & Replication
