# Infrastructure Validation

The following tests were carried out during the deployment of the hybrid infrastructure.

| Component | Test | Result |
|---|---|---|
| Hyper-V NAT | VM `10.0.0.5` accessed an external website | Passed |
| DHCP | Windows 11 client obtained an address from the configured scope | Passed |
| Domain Join | Windows 11 client joined the AD domain | Passed |
| Entra Connect Sync | On-premises user accounts appeared in Entra ID | Passed |
| Custom UPN | Test user's updated UPN synchronised successfully | Passed |

