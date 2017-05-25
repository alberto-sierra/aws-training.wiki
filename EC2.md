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

## Volume types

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

## SSH key pairs

`aws ec2 import-key-pair --key-name <key-name> --public-key-material file://<public-key-path>`

## Launch an instance

`aws ec2 run-instances --image-id <ami-id> --count <number-of-instances> --instance-type <instance-type> --key-name  --security-groups <security-group> --subnet-id <subnet-id>`

## Status checks

* **System**: Virtualization hardware checks
* **Instance**: OS-level checks
