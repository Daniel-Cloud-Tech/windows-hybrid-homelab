# Infrastructure Validation

The following tests were carried out during the deployment of the hybrid infrastructure.

| Component | Test | Result |
|---|---|---|
| Hyper-V NAT | VM `10.0.0.5` accessed an external website | Passed |
| DHCP | Windows 11 client obtained an address from the configured scope | Passed |
| Domain Join | Windows 11 client joined the AD domain | Passed |
| Entra Connect Sync | On-premises user accounts appeared in Entra ID | Passed |
| Custom UPN | Test user's updated UPN synchronised successfully | Passed |

<img width="841" height="642" alt="image" src="https://github.com/user-attachments/assets/d947f0cf-0e27-4fec-8b64-a6ee8a5b121e" />


<img width="697" height="575" alt="image" src="https://github.com/user-attachments/assets/c9e6b4db-3c6c-438c-a54c-2f004a83055a" />



<img width="577" height="332" alt="image" src="https://github.com/user-attachments/assets/e254f3d7-37ea-4185-b7f7-822e5db2b509" />



<img width="652" height="147" alt="image" src="https://github.com/user-attachments/assets/e0e07216-9547-42f7-9770-f7e36654f99e" />



<img width="982" height="52" alt="image" src="https://github.com/user-attachments/assets/02e64a2e-2679-43e7-8b4e-32f3ddff660e" />
