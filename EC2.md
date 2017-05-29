### Elastic Compute Cloud (EC2)

> Amazon EC2 is a web service that provides resizable compute capacity in the cloud.

## Pricing options

* **On-demand**: fixed rate by the hour with no commitment
* **Reserved**: discounted capacity reservation on long-term commitments (1-3 year)
* **Spot**: allows for price bidding on instance capacity. any fractioned use time (less than 1h) will be **only** charged when the instance is terminated by the customer.
* **Dedicated**: dedicated physical machines, can be purchased on-demand

## Instance types

| Type  | Description
| :---: | ---
| **D** | Dense storage (density)
| **I** | High-speed storage (IOPS)
| **R** | Memory optimized (RAM)
| **T** | General purpose, low cost
| **M** | General purpose (Main choice)
| **C** | Compute optimized (Compute)
| **G** | Graphics intensive (Graphics)
| **F** | Field programmable gate array (FPGA)
| **P** | Graphics/General purpose GPU (Pictures)
| **X** | Memory optimized (eXtreme memory)

## EBS

* block-based storage
* automatically replicated within the same AZ
* root volume deleted by default on instance termination
* root volumes from **stock** AMIs cannot be encrypted
* EBS-backed instances can be stopped, started and restarted without data loss.

## Snapshots

* point in time copies of a volume
* snapshots are incremental
* snapshots of encrypted volumes are encrypted automatically
* volumes restored from encrypted snapshots are encrypted automatically
* a snapshot of a root volume for an AMI cannot be deleted until the AMI is de-registered
* snapshots are stored in S3
* to snapshot a root volume the instance must be stopped

## Volumes
* volumes are stored on EBS
* types
  * General purpose SSD (**GP2**): < 10000 IOPS
  * Provisioned IOPS SSD (**IO1**): > 10000 IOPS, NoSQL DBs
  * Throughput Optimized HDD (**ST1**): Big Data, Logging, Data Warehousing, no boot disk.
  * Cold HDD (**SC1**): lowest cost for infrequent access, file server, no boot disk.
  * Magnetic (**Standard**): lowest cost per GB, bootable.

## Termination protection

* Off by default

## Security groups

* layer-4 ACLs (virtual firewall)
* security groups are stateful
* implicit deny
* inbound access blocked by default, outbound allowed
* cannot add deny rules or block traffic
* a single instance can have multiple security groups assigned
* changes to security groups are applied immediately

## Instance meta-data
* http://169.254.169.254/latest/meta-data
* user-data is limited to 16KB
* user-data must be base64-encoded
* user-data is executed only at launch

## SSH key pairs

`aws ec2 import-key-pair --key-name <key-name> --public-key-material file://<public-key-path>`

## Launch an instance

`aws ec2 run-instances --image-id <ami-id> --count <number-of-instances> --instance-type <instance-type> --key-name  --security-groups <security-group> --subnet-id <subnet-id>`

## Status checks

* **System**: Virtualization hardware checks
* **Instance**: OS-level checks

## RAID
* it can be used to improve I/O performance
* snapshots must be application-consistent
  * freeze the filesystem
  * unmount the RAID array
  * shut down the instance

## AMI (Amazon Machine Image)
* AMIs are regional
* can be created from snapshots
* can use encrypted root volume
* encrypted AMIs cannot be shared
* EBS-backed
  * optionally, root volumes can be kept after instance deletion
* instance storage backed (ephemeral storage)
  * cannot be stopped
  * if the underlying host fails, data is lost

## [Elastic Load Balancing (ELB)](https://github.com/alberto-sierra/aws-training/wiki/ELB)

## Auto-Scaling
> helps you maintain application availability and allows you to scale your Amazon EC2 capacity up or down automatically according to conditions you define

* when Auto Scaling detects a failed health check, it can replace the instance automatically
* an **Auto Scaling group** contains a collection of EC2 instances that share similar characteristics and are treated as a logical grouping for the purposes of fleet management and dynamic scaling
* a **launch configuration** is a template that an Auto Scaling group uses to launch EC2 instances (ID of the AMI, the instance type, a key pair, one or more security groups, and a block device mapping)
* auto scaling groups are regional constructs. They can span Availability Zones, but not AWS regions.
* **lifecycle hooks** let you take action before an instance goes into service or before it gets terminated
* **stateful instance**: an instance that has data on it, which exists only on that instance

## Placement Groups
> A placement group is a logical grouping of instances within a single Availability Zone. Placement groups are recommended for applications that benefit from low network latency, high network throughput, or both.

* cannot span multiple AZs
* name must be unique within the AWS account
* only specific instances types (http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html#concepts-placement-groups)
* AWS recommends to run homogeneous instances (same size/family)
* placement groups cannot be merged
* an existing instance cannot be moved to a placement group
