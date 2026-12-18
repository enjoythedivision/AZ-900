# AZ-900 | Identity, access and security

## Identity and security

**Authentication** verifies who you are. **Authorization** determines what you can do. Signing in successfully doesn't mean you can delete a VM.

| Term | English |
| --- | --- |
| Microsoft Entra ID | Cloud directory for users, groups and applications. External identities let partners use their own accounts. |
| Entra Domain Services | Managed domain services for older apps that need domain join, LDAP or Kerberos. |
| Single sign-on (SSO) | Sign in once to access several connected apps. |
| MFA | Combine different factors, such as a password and a registered phone. Two passwords count as one factor type. |
| Passwordless | Sign in with a passkey or Windows Hello. |
| Conditional Access | Evaluate signals such as device status or location and require MFA or block access. |
| Azure RBAC | Assign a role to an identity at a scope. Reader views resources, Contributor manages resources, Owner can also assign roles. |
| Zero Trust | Verify each request, grant minimum necessary access and assume a breach is possible. |
| Defense in depth | Combine controls at several layers, such as MFA, network filtering and data encryption. |
| Defender for Cloud | Find security weaknesses, recommend fixes and detect threats on protected workloads. |

## Trace a sign-in

A tenant is an organization's directory in Entra ID. Several Azure subscriptions can trust that tenant. The directory holds identities. The subscription organizes Azure resources and their charges. An employee can exist in the directory without having access to any subscription.

1. A consultant signs in with a partner account invited through B2B collaboration. SSO lets the consultant reuse a sign-in session across supported apps. A customer signing into a retail site is another use of external identities.

2. Conditional Access evaluates the sign-in. From an unfamiliar location the consultant may need MFA. Factors include something you know (PIN), have (security key) or are (fingerprint). A passwordless method can satisfy multiple factors.

3. Azure RBAC checks the requested operation. A role assignment combines a principal, a role definition and a scope. In “give the support group Reader on the production resource group”, support is the principal, Reader defines the actions, and the resource group sets the boundary.

## Two common permission mistakes

A user has Contributor on the subscription and Reader on one resource group. The inherited Contributor permissions remain. To limit access, change the broader assignment. Adding a narrower Reader assignment does not remove existing permissions.

Reading a storage account's settings is a management operation. Downloading a blob is a data operation. For direct access through Entra ID, Storage Blob Data Reader grants permission to read blob contents. The ordinary Reader role alone only covers management information.

## Security layers

Start with physical access, then identity, the network perimeter, internal networks, compute, the application and the data. A stolen password may be stopped by MFA. If someone obtains a valid session, limited RBAC permissions and network restrictions can still reduce the damage. Defender for Cloud highlights weaknesses such as exposed management ports and can provide threat alerts through enabled protection plans.

---

[Study guide](README.md) · [Costs, governance and management](06-governance.md)
