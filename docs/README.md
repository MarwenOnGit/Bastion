# Bastion architecture

How the Bastion landing zone is built, how each part maps to Microsoft's Azure landing
zone (ALZ) guidance, and why it differs where it does. The project overview is in the
[root README](../README.md). Current deployment state is in [STATUS.md](STATUS.md):
the code is written and statically tested, nothing is applied yet, and every control is
in its audit effect.

## Contents

1. [Azure resources](#1-azure-resources)
2. [Delivery and identity](#2-delivery-and-identity)
3. [Mapping to Azure landing zones](#3-mapping-to-azure-landing-zones)
4. [Platform landing zone: design and choices](#4-platform-landing-zone-design-and-choices)
5. [Application landing zone: design and choices](#5-application-landing-zone-design-and-choices)
6. [Governance: design and choices](#6-governance-design-and-choices)
7. [Delivery and identity: design and choices](#7-delivery-and-identity-design-and-choices)
8. [Known gaps](#8-known-gaps)
9. [References](#9-references)

## 1. Azure resources

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.png">
  <img alt="Bastion Azure resources: governance at subscription scope, hub resource group as the platform landing zone, spoke resource group as the application landing zone, test, identity and state resource groups, and Huginn's Log Analytics workspace" src="images/architecture.png">
</picture>

| Resource group | ALZ role | Contents | Stack |
|---|---|---|---|
| `bastion-hub-rg` | Platform: connectivity | `vnet-bastion-hub` 10.10.0.0/16, `snet-shared-services` 10.10.1.0/24, private DNS zones for blob and vault | `infra/network` |
| `bastion-identity-rg` | Platform: identity | `id-bastion-policy` only. No CI identity has Contributor here | `infra/bootstrap` |
| `bastion-spoke-app-rg` | Application landing zone (corp) | `vnet-bastion-spoke-app` 10.20.0.0/16, `snet-app` 10.20.1.0/24, `snet-private-endpoints` 10.20.2.0/24, storage account, Key Vault, 2 private endpoints | `infra/network`, `infra/workload` |
| `bastion-test-rg` | Sandbox | Short-lived resources created by the policy tests | `tests/policy` |
| `bastion-tfstate-rg` | Platform: management (state) | Terraform state storage account | `infra/bootstrap` |
| `huginn-sentinel-rg` | Platform: management (logs) | `law-huginn` and Microsoft Sentinel, owned by the Huginn project. Bastion adds one role assignment and a CanNotDelete lock on `law-huginn` | not managed here |

Subscription scope: the `bastion-baseline` policy initiative (21 controls), budget
`bastion-monthly`, Defender for Cloud foundational CSPM (Free) and its security contact.
Tenant scope: management groups `bastion` > `bastion-platform`, `bastion-landing-zones`,
`bastion-sandbox`.

## 2. Delivery and identity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pipeline-dark.png">
  <img alt="Bastion delivery: GitHub Actions workflows exchange OIDC tokens for three Entra ID app registrations, each scoped to one role; the operator laptop runs the bootstrap; policy denials flow from the Activity log to law-huginn and Sentinel" src="images/pipeline.png">
</picture>

| Workflow | Trigger | Identity | Roles |
|---|---|---|---|
| `ci.yml` | every push | none | none |
| `plan.yml` | push to `bastion-dev`, pull requests | `bastion-github-plan` | Reader (subscription), Storage Blob Data Reader (`tfstate` container) |
| `drift.yml` | nightly on `main` | `bastion-github-plan` | same |
| `apply.yml` | manual, environment `bastion-apply` | `bastion-github-apply` | Reader, Cost Management Contributor, Bastion Policy Author, Bastion Defender Settings (subscription); Bastion Policy Assigner (the four Bastion groups); Contributor (hub and spoke groups); Bastion Policy Identity Reference (`id-bastion-policy` only); Storage Blob Data Contributor (`tfstate` container) |
| `policy-tests.yml` | manual and nightly, environment `bastion-policy-tests` | `bastion-policy-tester` | Contributor (`bastion-test-rg`) |

The policy identity `id-bastion-policy` is not a CI identity. It holds Monitoring
Contributor and Website Contributor on the hub, spoke and test groups, and the custom
role Bastion Diagnostics Destination on `law-huginn`.

The bootstrap (`infra/bootstrap`) is applied from the operator's laptop with local state.
It creates the five resource groups, the state account, the three app registrations and
their federated credentials, every role assignment, the six custom roles, the policy
identity, the delete lock on `law-huginn` and the management groups.

| Custom role | Actions | Assigned to |
|---|---|---|
| Bastion Policy Author | `policyDefinitions` and `policySetDefinitions`: read, write, delete | apply, subscription |
| Bastion Policy Assigner | `policyAssignments`: read, write, delete | apply, the four Bastion groups (subscription only if `allow_subscription_audit_assignment`) |
| Bastion Defender Settings | `Microsoft.Security/pricings` read, write; `securityContacts` read, write, delete | apply, subscription |
| Bastion Policy Identity Reference | `userAssignedIdentities/read`, `userAssignedIdentities/assign/action` | apply, the `id-bastion-policy` resource |
| Bastion Diagnostics Destination | `workspaces/read`, `workspaces/sharedKeys/action` | `id-bastion-policy`, `law-huginn` |
| Bastion VM Operator | read, start, stop, restart, deallocate VMs and container groups | not assigned by default |

## 3. Mapping to Azure landing zones

ALZ separates a **platform landing zone** (shared connectivity, identity and management
services, run by a platform team) from **application landing zones** (one per workload,
governed by policies inherited from management groups). Each is normally a subscription.

Bastion runs on one Azure for Students subscription, which cannot be split and also
holds the Huginn, Fenrir and CTF labs. Each ALZ subscription is therefore a resource
group, and resource groups are the boundary for both RBAC and policy. CAF lists a single
subscription with resource-group-level policy and RBAC as a valid starting point, and
describes how to move from it to full ALZ (see
[References](#9-references)).

| ALZ element | ALZ default | Bastion |
|---|---|---|
| Management group hierarchy | Root > Platform (Connectivity, Identity, Management), Landing zones (Corp, Online), Sandbox, Decommissioned | `bastion` > `bastion-platform`, `bastion-landing-zones`, `bastion-sandbox`. Created, but the subscription is not moved under it and nothing is assigned there ([ADR 0001](adr/0001-resource-groups-instead-of-subscriptions.md)) |
| Connectivity subscription | Hub VNet or Virtual WAN, Azure Firewall, VPN or ExpressRoute gateway, DDoS, private DNS zones | `bastion-hub-rg`: hub VNet, private DNS zones. Firewall, gateway and Azure Bastion subnets reserved, not deployed ([ADR 0007](adr/0007-no-firewall-gateway-or-azure-bastion-service.md)) |
| Management subscription | Central Log Analytics workspace, Activity log export, Azure Monitor Agent | Huginn's `law-huginn`, reused. Diagnostic settings by policy. No agent: no VMs |
| Identity subscription | Domain controllers, identity services | `bastion-identity-rg`, holding only the policy identity. No domain controllers needed. CI identities and roles are created by the bootstrap |
| Corp application landing zone | Spoke VNet peered to the hub, no public endpoints, Private Link for PaaS | `bastion-spoke-app-rg` |
| Sandbox | Isolated, relaxed policies | `bastion-test-rg`. Same baseline as the other groups, because the tests need the real effects |
| Policy assignment | Per management group, archetype per level | Per resource group, one initiative ([ADR 0002](adr/0002-policy-scope-and-exclusions.md)) |
| Rollout | `enforcementMode: DoNotEnforce`, then `Default` | Effect parameters: Audit, then Deny, one control at a time ([ADR 0003](adr/0003-audit-before-deny.md)) |
| Implementation | ALZ accelerator, `avm-ptn-alz`, EPAC | Hand-written `azurerm` and a JSON policy source of truth ([ADR 0009](adr/0009-why-not-the-alz-terraform-module.md)) |

The comparison against the eight CAF design areas and every ALZ policy assignment is in
[ALZ-ALIGNMENT.md](ALZ-ALIGNMENT.md).

## 4. Platform landing zone: design and choices

### Connectivity (`bastion-hub-rg`)

| Address range | Use |
|---|---|
| 10.10.0.0/26 | `AzureFirewallSubnet`, reserved |
| 10.10.0.64/27 | `GatewaySubnet`, reserved |
| 10.10.0.128/26 | `AzureBastionSubnet`, reserved |
| 10.10.1.0/24 | `snet-shared-services` |

| Choice | Alternative | Reason |
|---|---|---|
| Hub and spoke | Virtual WAN | One spoke. Virtual WAN adds a paid hub for no benefit at this size |
| No Azure Firewall, gateway, Azure Bastion service or DDoS plan | ALZ connectivity defaults | Each costs more per month than the student credit. The ranges are reserved so they can be added without renumbering. In production: firewall in the hub, route table with 0.0.0.0/0 to it on every spoke subnet, gateway with "use remote gateways" on the spoke peering |
| NSG on every subnet, ending in explicit `deny-all-inbound` and `deny-all-outbound` at priority 4096 | Azure default rules | The defaults allow all VNet traffic (`AllowVnetInBound`, which includes the peered hub) and all internet outbound. With no firewall, NSGs are the only traffic control. Allowed outbound: 443 to the private endpoint subnet, to `AzureActiveDirectory` and to `AzureMonitor` |
| Peering with `allow_forwarded_traffic = false`, `allow_gateway_transit = false` | Transit settings on | No firewall or gateway exists to forward through. A second spoke would peer only with the hub, so there is no spoke-to-spoke path |
| Private DNS zones `privatelink.blob.core.windows.net` and `privatelink.vaultcore.azure.net` in the hub, linked to both VNets | Zones per spoke | ALZ keeps DNS as a central platform service. Any future spoke links to the same zones |

### Management

| Choice | Alternative | Reason |
|---|---|---|
| Reuse Huginn's `law-huginn` | A Bastion workspace | ALZ wants one central workspace. Huginn already exports the subscription Activity log, including the Policy category, so a policy denial in Bastion is already visible to Sentinel |
| Diagnostic settings by DeployIfNotExists (Key Vault, NSG, blob) | Diagnostic settings in Terraform | New resources are covered whoever creates them |
| Bastion Diagnostics Destination (`workspaces/read`, `workspaces/sharedKeys/action`) on `law-huginn` for the policy identity | Log Analytics Contributor, which the built-in definitions name | Microsoft Learn documents these two actions as enough to use a workspace as a diagnostic settings destination. Log Analytics Contributor also grants VM extension writes and storage `listKeys`. On the Bastion groups the identity gets Monitoring Contributor instead, for the same reason |
| CanNotDelete lock on `law-huginn` | None | Nobody can delete the workspace Huginn's detections depend on, including from the Huginn repository, until the lock is removed. With the role assignment, this is one of the two writes Bastion makes outside its own groups |
| `protect_diagnostic_settings` (DenyAction on delete, from ALZ `DenyAction-DiagnosticLogs`) | None | Deleting diagnostic settings is how an attacker with Contributor blinds the SIEM before acting |
| State account: Entra ID only (shared key off, no SAS), TLS 1.2, versioning, 14-day soft delete, blob logs to `law-huginn` | Storage key in a CI secret | No secret to leak. It keeps a public endpoint because GitHub-hosted runners have no private path into the VNet |
| No policy assignment on `bastion-tfstate-rg` | Assign the baseline everywhere | A wrong Deny there would lock the pipeline out of its own state |

### Identity and access

| Choice | Alternative | Reason |
|---|---|---|
| Three app registrations with federated credentials, no secrets | Client secret or certificate | Short-lived tokens only ([ADR 0005](adr/0005-oidc-with-id-based-subjects.md)) |
| ID-based OIDC subjects (`repo:<owner>@<owner-id>/<repo>@<repo-id>:<context>`) | Name-based subjects | GitHub issues ID-based subjects for this repository. A deleted and recreated repository with the same name does not inherit the trust |
| Apply and test identities trust a GitHub environment subject only | Branch subject | A job gets the environment subject only after passing the environment's protection rules (required reviewer, `main` only) |
| No CI identity has Owner, User Access Administrator or RBAC Administrator | Contributor at subscription | CI cannot create role assignments, so it cannot grant itself more ([ADR 0006](adr/0006-ci-identities-and-least-privilege.md)) |
| Custom roles Bastion Policy Author, Bastion Policy Assigner and Bastion Defender Settings for apply | Resource Policy Contributor and Security Admin at subscription scope | Resource Policy Contributor covered assignments and exemptions anywhere in the subscription, so apply could have put a Deny on the Fenrir lab. Security Admin covered every Defender plan and also `policyAssignments/*` at subscription scope. The custom roles carry only the operations the governance stack performs, and assignments are allowed only on the Bastion groups |
| `id-bastion-policy` in its own `bastion-identity-rg`, user-assigned, created by the bootstrap | Identity in the hub group, or system-assigned per assignment | The identity can write diagnostic settings and reach `law-huginn`. When it lived in the hub, apply's Contributor there was enough to attach it to new compute and run code as it. Now apply can only read it and attach it to a policy assignment (Bastion Policy Identity Reference), and conftest fails any plan where another resource references it. Its roles are granted once by the bootstrap, so CI never needs `roleAssignments/write`. Tagged `bastion-protected`, so `delete_protection` (DenyAction) blocks deleting it |
| Management groups created by the bootstrap | Created by CI | The creator of a management group becomes its Owner |
| Custom role `Bastion VM Operator` (start, stop, restart, read; `NotActions` on Run Command, exec, extensions, VM login, publishing credentials) | Virtual Machine Contributor | Azure Policy cannot block actions such as Run Command or container exec. Least privilege is the control ([ADR 0008](adr/0008-rbac-for-actions-policy-cannot-block.md)) |

## 5. Application landing zone: design and choices

`bastion-spoke-app-rg` follows the ALZ **corp** archetype: no inbound path from the
internet, PaaS reached through Private Link, DNS provided by the platform hub.

| Component | Configuration |
|---|---|
| `snet-app` 10.20.1.0/24 | NSG: deny all inbound; outbound only 443 to `snet-private-endpoints`, `AzureActiveDirectory`, `AzureMonitor` |
| `snet-private-endpoints` 10.20.2.0/24 | NSG: inbound 443 from `snet-app` and from `snet-shared-services` only; deny all outbound. `private_endpoint_network_policies = "Enabled"` so the NSG applies to private endpoint traffic |
| Storage account | `public_network_access_enabled = false`, `shared_access_key_enabled = false`, `default_to_oauth_authentication = true`, TLS 1.2, HTTPS only, no public blobs, no local users or SFTP, infrastructure encryption, network default action Deny |
| Key Vault | `public_network_access_enabled = false`, `rbac_authorization_enabled = true`, purge protection, network default action Deny |
| Private endpoints | One for `blob`, one for `vault`, each with a DNS zone group pointing at the hub's private DNS zone |

| Choice | Alternative | Reason |
|---|---|---|
| Subnets declared inline in the VNet with `security_group` | `azurerm_subnet` plus a separate NSG association | A separate subnet is created before its NSG is attached. The `subnet_nsg` control (ALZ `Deny-Subnet-Without-Nsg`) would deny it once in Deny |
| `default_outbound_access_enabled = false` on every subnet | Default outbound access | No implicit internet egress IP. Enforced by `subnet_private` |
| Shared key disabled on storage | Keys allowed, `listKeys` blocked | Policy cannot block `listKeys`. With shared key off, the keys it returns cannot authenticate (Fenrir P-12) |
| DNS zone groups in Terraform | ALZ `Deploy-Private-DNS-Zones` policy | Two endpoints. A policy adds no value at this size |
| No public IPs, no VMs, no other compute that can carry a managed identity | Allowed with NSG rules | `denied_resource_types` blocks public IPs and prefixes, paid network appliances, VMs and scale sets, and container groups, Automation accounts, deployment scripts, Container Apps and jobs, App Service sites, Batch accounts and Logic Apps. With no compute, there is no Run Command target (Fenrir X-08) and nowhere to run code as `id-bastion-policy` |
| Workload stack applied for demos and destroyed after | Always on | 2 private endpoints cost about $15 a month ([COST.md](COST.md)) |

The network stack and the workload stack do not read each other's state. The workload
finds the subnet and DNS zones with data sources, by name.

## 6. Governance: design and choices

`bastion-baseline` is one initiative of 21 controls: 23 built-in definitions and 6
custom ones (2 built-ins copied to add an effect parameter, 2 ALZ Deny definitions, 2
DenyAction definitions). Areas: storage, Key Vault, containers and App Service, network,
cost and exposure, allowed locations and required tags, logging, delete protection.
Definition IDs, versions and MCSB v2 mapping are in [POLICIES.md](POLICIES.md).

| Choice | Alternative | Reason |
|---|---|---|
| Definitions at subscription scope, assignments on `bastion-hub-rg`, `bastion-spoke-app-rg`, `bastion-test-rg`, `bastion-identity-rg` only | Management group assignment | A management group assignment would reach the Fenrir lab, which is insecure on purpose, and the Huginn and CTF groups. Enforced four times: the apply identity can only assign on these groups (Bastion Policy Assigner), Terraform variable validation, a conftest rule on the plan, review in the `bastion-apply` environment. The management group hierarchy stays empty |
| Optional subscription assignment, audit effects only, protected groups in `not_scopes` | None | Compliance reporting across the subscription with no way to block or change a lab. Off by default; it also needs `allow_subscription_audit_assignment` in the bootstrap so apply may assign at subscription scope. `not_scopes` has no wildcards, so `ctf-*` groups are listed by name |
| One effect parameter per control, values in `policies/effects.json` | `enforcementMode: DoNotEnforce` | Enforcement mode is per assignment; Bastion needs per control. `DoNotEnforce` writes no Activity log entry, the Audit effect does, so the audit phase is visible in Sentinel |
| Built-ins first, then ALZ library definitions copied with MIT attribution, then custom | Custom definitions | Microsoft maintains built-ins as resource providers change. Each copy names its source and version |
| DenyAction for diagnostic settings and tagged resources | None | DenyAction supports only `delete`. Used where deletion is the attack |
| Budget $20 a month, alerts at 50/80/100% actual and 100% forecast | None | A budget only alerts. The Azure for Students spending limit is what stops spending |
| Defender for Cloud foundational CSPM (Free) | Paid Defender plans | Cost. conftest rejects any plan with tier Standard |

Every policy denial writes `Microsoft.Authorization/policies/deny/action` to the Activity
log with the assignment name. Huginn ingests that log, so a blocked attempt is also a
detection. The KQL is in [PREVENT-DETECT.md](PREVENT-DETECT.md).

## 7. Delivery and identity: design and choices

| Choice | Alternative | Reason |
|---|---|---|
| Four stacks: bootstrap, governance, network, workload | One stack | Different owners and lifetimes. Bootstrap holds everything that needs rights CI must not have. Workload is short-lived |
| `terraform plan -lock=false` for the plan identity | Plan with a state lock | A state lock is a blob lease, which is a write. The plan identity only reads state |
| conftest (`opa/bastion.rego`, with rule tests in `opa/bastion_test.rego`) on every plan and before every apply | Review only | Rejects assignments outside `bastion-*` groups, non-audit effects at subscription scope, shared keys, ACR admin user, paid Defender tiers, firewalls and gateways, and any resource other than a policy assignment that references `id-bastion-policy` |
| Budget alert address as an Actions secret, `sensitive = true` in Terraform | Repository variable | Variables are printed unmasked in public workflow logs. The address is personal data, not a credential: Azure sign-in stays OIDC only, and this is the only secret the static tests allow |
| Live policy tests in `bastion-test-rg` | Static checks only | Each test sends a deliberately non-compliant request and passes only if Azure denies it with that control's policy. `run-all.sh` runs a test only when its control is Deny or DenyAction |
| Nightly `drift.yml` | Manual checks | Fails if Azure no longer matches the code, and publishes the compliance report |
| Actions pinned to commit SHA, `permissions: {}` at the top of every workflow, tool downloads checked by SHA-256 | Tag references | Supply chain |
| `resource_provider_registrations = "none"` in the CI stacks | azurerm default | azurerm 4.x registers providers by default, which CI has no right to do. The bootstrap registers them |

## 8. Known gaps

| Gap | Effect | Path |
|---|---|---|
| One subscription | One blast radius. Budget, Defender and provider registration are shared with the labs | Move to ALZ: deploy it in parallel, move each resource group to its own subscription |
| Same baseline on platform, application and sandbox groups | ALZ gives each management group its own archetype | Split the initiative when a second, internet-facing (online) workload is added |
| No Entra ID P1/P2 | No PIM, no Conditional Access, no sign-in or Graph activity logs in Log Analytics. The operator holds a standing Owner | Licence-dependent |
| Policy cannot block POST actions (Run Command, exec, `listKeys`, `listCredentials`) | A principal with Contributor can still run them | RBAC and detection in Huginn ([ADR 0008](adr/0008-rbac-for-actions-policy-cannot-block.md)) |
| Not deployed | No control is proven against Azure | Phase 6 in [STATUS.md](STATUS.md) |

## 9. References

Microsoft documentation:

- [What is an Azure landing zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)
- [Azure landing zone design areas](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-areas)
- [Management groups in Azure landing zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups)
- [Transition a single subscription with no management groups](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/align-scenario-single-subscription)
- [Hub-spoke network topology in Azure](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)
- [Azure private endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Default outbound access in Azure](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Azure Policy assignment structure: enforcement mode](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure)
- [Azure Policy denyAction effect](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deny-action)
- [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)
- [Azure Landing Zones Library](https://github.com/Azure/Azure-Landing-Zones-Library)

In this repository: [ARCHITECTURE.md](ARCHITECTURE.md), [ALZ-ALIGNMENT.md](ALZ-ALIGNMENT.md),
[POLICIES.md](POLICIES.md), [PREVENT-DETECT.md](PREVENT-DETECT.md), [adr/](adr).

Diagram icons: Azure Public Service Icons (Microsoft), GitHub and Terraform marks from
svgl, GitHub Actions mark from gilbarbara/logos, Lucide. Trademarks belong to their owners.
