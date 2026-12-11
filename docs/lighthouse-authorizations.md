# Azure Lighthouse authorizations

The main template requests seven Azure roles for **3rd Line Support** and three for **1st Line Support**. The Azure Optimization Engine (AOE) template requests one role, **Reader**, for the Automation account identity supplied at deployment. Each template creates a Lighthouse registration assignment at the selected **customer subscription**, so its authorizations apply across that subscription's resource groups. These are the grants declared in source. Confirm active grants in the customer's Azure Lighthouse **Delegations** view. [Main registration](../template.json#L80) · [AOE registration](../AOE/lighthouse-template.json#L50) · [How Lighthouse delegations appear in Azure](https://learn.microsoft.com/en-us/azure/lighthouse/concepts/cross-tenant-management-experience#current-limitations)

## How to read an authorization

| Field | Meaning |
| --- | --- |
| `managedByTenantId` | The Microsoft Entra tenant that contains the identity receiving access. |
| `principalId` | The Entra **object ID** of the user, security group or service principal receiving access in that tenant. For a managed identity, use its principal ID. |
| `principalIdDisplayName` | A label supplied by the template author or deployer to explain the authorization to the customer. Use the object ID to verify the recipient. |
| `roleDefinitionId` | The GUID of the Azure built-in role that defines what the principal can do at the delegated scope. Multiple entries for the same principal combine their permissions. |

[Microsoft Learn’s guide to Lighthouse authorizations](https://learn.microsoft.com/en-us/azure/lighthouse/how-to/onboard-customer#define-roles-and-permissions) · [How Azure RBAC determines access](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview#how-azure-rbac-determines-if-a-user-has-access-to-a-resource)

## Italik Managed Azure Support

Both support principals are in the managing tenant specified by the template, `afa027b3-41dc-4cd0-8d83-690eb07dd626`. The headings below use the template's display names. [Managing tenant and authorizations](../template.json#L23)

### Azure Lighthouse - 3rd Line Support

**Principal ID:** `297d299a-c473-4e67-b2ae-031ca2877633`. Each row is a separate authorization for this object. Its direct Contributor grant gives it broad resource-management access alongside the more specific roles. [3rd Line authorizations](../template.json#L25)

| Azure role | Role definition ID | What this entry permits |
| --- | --- | --- |
| Contributor | `b24988ac-6180-42a0-ab88-20f7382dd24c` | Creates, changes and deletes Azure resources. Azure RBAC role assignment is excluded from this role. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/privileged#contributor) |
| Key Vault Contributor | `f25e0fa2-a7c8-4377-a976-54943a77a395` | Manages vault configuration. Reading secret values, keys or certificates requires separate data access. On vaults using the access-policy permission model, this role can change who has data access. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security#key-vault-contributor) |
| Security Admin | `fb1c8493-542b-48eb-b624-b4c8fea62acd` | Manages Defender for Cloud security policies and connectors, dismisses alerts and recommendations, and manages Azure Policy definitions, assignments and exemptions. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/security#security-admin) |
| Backup Contributor | `5e467623-bb1f-42f4-a55d-6e525e11384b` | Configures backups, manages policies and protected items, and runs backup and restore operations. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#backup-contributor) |
| Network Contributor | `4d97b98b-1d4f-4787-a291-c67834d212e7` | Creates and manages Azure network resources such as virtual networks, subnets and network security groups. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/networking#network-contributor) |
| Reader | `acdd72a7-3385-48ef-bd42-f606fba81ae7` | Reads resource configuration and other management information across the subscription. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader) |
| User Access Administrator | `18d7d88d-d35e-4fb5-a5c3-7773c20a72d9` | Can assign Contributor to managed identities in the customer tenant within the delegated scope. Microsoft also documents permission to create support incidents. Lighthouse limits the role-assignment power to the recipients and roles described below. [Lighthouse onboarding guidance](https://learn.microsoft.com/en-us/azure/lighthouse/how-to/onboard-customer) |

**How delegated assignment works.** Only the User Access Administrator entry has `delegatedRoleDefinitionIds`. Its single value, `b24988ac-6180-42a0-ab88-20f7382dd24c`, authorizes 3rd Line Support to grant **Contributor** to a customer-tenant managed identity, for example an identity Azure Policy uses for remediation. Making that grant requires a separate role assignment. The template's earlier Contributor entry gives 3rd Line Support its **own** Contributor access. [Direct grant](../template.json#L26) · [Delegated role list](../template.json#L55) · [Microsoft Learn on managed identity role assignment](https://learn.microsoft.com/en-us/azure/lighthouse/how-to/deploy-policy-remediation#create-a-user-who-can-assign-roles-to-a-managed-identity-in-the-customer-tenant)

### Azure Lighthouse - 1st Line Support

**Principal ID:** `2ef1ef87-4c7d-456c-ac02-fbe10f8852c8`. This principal can inspect resources, monitor backups and manage virtual machines across the delegated subscription. [1st Line authorizations](../template.json#L63)

| Azure role | Role definition ID | What this entry permits |
| --- | --- | --- |
| Backup Reader | `a795c7a0-d4a2-40c1-ae25-d81f01202912` | Views backup jobs, policies and recovery points. The role also covers Recovery Services vault monitoring configuration (`monitoringConfigurations/*`) and resolving monitoring alerts (`monitoringAlerts/write`). [Role definition and action list](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#backup-reader) |
| Reader | `acdd72a7-3385-48ef-bd42-f606fba81ae7` | Reads resource configuration and other management information across the subscription, including resources outside Azure Backup. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader) |
| Virtual Machine Contributor | `9980e02c-c2be-4d73-94e8-173b1dc7cf3c` | Creates, manages and deletes virtual machines, scale sets and managed disks. The role also permits managing network interfaces and retrieving storage account keys within the delegated subscription. [Role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor) |

## Azure Optimization Engine

The AOE template takes `managedByTenantId`, `principalId` and `principalIdDisplayName` at deployment. All three are required. The parameter descriptions identify the intended recipient as the **AOE Automation account’s system-assigned managed identity** and request the account name as the display label. [Identity parameters](../AOE/lighthouse-template.json#L19)

| Template principal | Azure role | Role definition ID | What this entry permits |
| --- | --- | --- | --- |
| The supplied `principalId` in the supplied managing tenant | Reader | `acdd72a7-3385-48ef-bd42-f606fba81ae7` | Reads resource configuration and other management information across the delegated subscription. Its permissions consist of control-plane reads (`*/read`), with no resource writes or data actions. [AOE authorization](../AOE/lighthouse-template.json#L42) · [Reader role definition](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader) |

Lighthouse authorizes operations through Azure Resource Manager. Some management permissions, such as retrieving storage account keys, can also give a principal an indirect route to customer data. This matters when assessing the Contributor and Virtual Machine Contributor grants above. [Microsoft Learn on role support and indirect data access](https://learn.microsoft.com/en-us/azure/lighthouse/concepts/tenants-users-roles#role-support-for-azure-lighthouse)

## Identity details to confirm in Entra

- **3rd Line and 1st Line Support.** Look up the two object IDs in managing tenant `afa027b3-41dc-4cd0-8d83-690eb07dd626`. Confirm each object's type and current display name. If it is a group, verify that it is a security group and review its membership to identify who receives access. The repository provides labels and IDs only. [Microsoft Learn on Lighthouse principals and security groups](https://learn.microsoft.com/en-us/azure/lighthouse/concepts/tenants-users-roles)
- **AOE.** For each deployment, compare the supplied tenant ID and principal ID with the intended Automation account's tenant and system-assigned identity object ID. The service principal in Entra should have that object ID. The deployment supplies the account label, so the label alone cannot establish which identity received Reader. [AOE parameter descriptions](../AOE/lighthouse-template.json#L19) · [Microsoft Learn on the Automation account identity](https://learn.microsoft.com/en-us/azure/automation/enable-managed-identity-for-automation)
