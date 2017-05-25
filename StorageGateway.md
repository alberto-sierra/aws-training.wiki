## AWS Storage Gateway

A service that connects an on-premises software appliance with cloud-based storage to provide seamless integration between an organization IT environment and AWS storage infrastructure.

* Gateway types:
    * **File gateway** (NFS) -> S3
    * Volumes gateway (block storage, iSCSI)
        * **Stored volumes** (entire dataset is stored locally) -> backed up in S3
        * **Cached volumes** (recently accessed data stored locally) -> backed up in S3
    * **Tape gateway (VTL)** -> S3/Glacier
