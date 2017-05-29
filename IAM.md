### General

* provides authentication and authorization
* create and administer user and access keys
* multifactor authentication
* object/service ACLs
* identity federation: AD, Facebook, etc.
* provides billing alarm with CloudWatch

## Access
* Programmatic access: Access Key ID and Secret Access Key
* Management console access: Username and password (+ 2FA)
* **roles**
  * more secure than access keys
  * easier to manage
  * universal (not regional)
  * changes are immediate

### Defaults

* The root account is the account created when the AWS account is setup. It has full administrator access.
* New users have NO permissions by default
* New users are assigned an Access Key ID and Secret Access Key when created (programmatic access only)

### Key terms

* **User**: Management console or programmatic access
* **Group**: Applies policies to users based on function
* **Role**: allows AWS resources to call other services.
* **Policy**: security permission document (JSON)

### AD federation
* uses SAML as authentication method
* authenticates first to AD, then to AWS console with SAML token.

### Web identity federation (WIF)
* authenticates via Facebook, Google, etc. and get an access token
* obtain temporary security credentials and assume role with Web Identity
* once the role has been assumed, AWS resources can be accessed
