# Infrastructure Implementation

## 1. Hyper-V Networking

Configured an internal Hyper-V virtual switch with NAT to provide internet connectivity for lab virtual machines without assigning them individual IP addresses on the physical network.

```powershell
New-VMSwitch -SwitchName "nat-switch" -SwitchType Internal
New-NetIPAddress -IPAddress 10.0.0.1 -PrefixLength 24 -InterfaceIndex 34
New-NetNat -Name Nat-Switch-Outside -InternalIPInterfaceAddressPrefix 10.0.0.0/24
```

The lab uses the `10.0.0.0/24` subnet with `10.0.0.1` as the NAT gateway.

## 2. Active Directory and Core Services

Deployed Active Directory Domain Services, DNS and DHCP to provide centralised identity management, name resolution and IP address allocation.

<img width="720" height="457" alt="image" src="https://github.com/user-attachments/assets/d7f096dd-dca7-4522-9276-49ac2a71e48a" />




- Configured DNS on `DC01` with `8.8.8.8` as an external forwarder.
- Configured a DHCP scope to reserve address space for statically assigned servers and limit dynamic address allocation.

- Deployed a Windows 11 client, joined it to the domain and tested DHCP connectivity.
- Deployed and domain-joined `SRV01`.

### Lessons Learned

Created a Hyper-V checkpoint before installing AD DS. After deciding to change the NetBIOS name, reverted to the checkpoint and reconfigured the domain.

<img width="462" height="177" alt="image" src="https://github.com/user-attachments/assets/f147763d-1447-4e6b-a1dd-c7c6371009c7" />

This reinforced the value of having a recovery point before significant infrastructure changes. For production domain controllers, a supported backup and recovery strategy is required rather than relying on checkpoints alone.

## 3. Hybrid Identity Integration

Configured Microsoft Entra Connect Sync to synchronise on-premises identities with Microsoft Entra ID.

<img width="1080" height="592" alt="image" src="https://github.com/user-attachments/assets/525831e5-e05d-4956-8019-feaf1f8c2049" />


### UPN Configuration

Initially, synchronised users received `.onmicrosoft.com` UPNs because the on-premises `.local` suffix was not verified in Entra ID.

To resolve this:

1. Added the verified custom domain as an alternative UPN suffix in Active Directory.
2. Updated one test user's UPN.
3. Triggered synchronisation and verified the new UPN in Entra ID.
4. Updated the remaining user accounts after successful validation.

<img width="812" height="681" alt="image" src="https://github.com/user-attachments/assets/a886f3ca-cfb1-4f6e-897f-5fafef5cd41b" />


### Synchronisation Scope

Configured Entra Connect Sync to synchronise only the standard users OU, keeping on-premises administrative accounts outside the selected synchronisation scope.

<img width="680" height="457" alt="image" src="https://github.com/user-attachments/assets/60896db5-8ef0-4ab8-a8af-63d69f5e5d2f" />



## 4. Future Improvements

- Develop a PowerShell script to automate bulk UPN updates.
- Build additional networking, security and automation projects on the existing hybrid infrastructure.

