# AZ-900 | Costs, governance and management

## Costs

Buying servers upfront is capital expenditure (CapEx). Paying for cloud usage is usually operating expenditure (OpEx). A VM's size, region, runtime and licensing affect its price. Disks and outbound data transfers can add charges. A stopped VM that remains allocated can still incur compute charges. Deallocating it stops that compute charge, while retained disks still cost money.

| Option | English |
| --- | --- |
| Pay as you go | Pay for metered usage without a long commitment. Useful for a short trial. |
| Reservations / Savings plan | For steady use, commit to a specific eligible resource configuration or to an hourly amount of eligible compute spend for a discount. |
| Spot VMs | Use spare capacity at a discount. Azure can reclaim it, so choose jobs that can restart. |
| Pricing Calculator | Estimate a planned deployment before creating it. |
| Cost Management | Analyze actual costs, forecast spending and set budget alerts. A budget alert alone won't shut down a VM. |
| Tags | Label resources with key-value pairs such as Department=Sales. Resources don't automatically inherit group tags. |

## Controls and deployment

| Tool | English |
| --- | --- |
| Microsoft Purview | Discover, classify and govern data, including sensitive personal information. |
| Azure Policy | Audit or enforce resource rules, such as allowing deployments only in approved regions. |
| Resource locks | CanNotDelete allows changes but blocks deletion. ReadOnly also blocks changes. Locks apply to management operations. |
| Azure portal / Cloud Shell | Manage resources visually in the portal or open a browser terminal with Bash or PowerShell. |
| Azure CLI / Azure PowerShell | List VMs with az vm list in the CLI or Get-AzVM in PowerShell. Both support scripts. |
| Azure Arc | Manage supported servers and Kubernetes clusters on site or in other clouds through Azure. |
| Azure Resource Manager (ARM) | The management layer handles requests from the portal, command line and other tools. |
| Infrastructure as code (IaC) | Describe the desired resources in a JSON ARM template or Bicep file. Reuse it to create matching test and production environments. |

## Estimate a monthly bill

Assume two test VMs run eight hours a day for 20 days at €0.25 per VM-hour. Compute costs 2 × 8 × 20 × €0.25 = €80. Two disks at €6 per month bring the total to €92 before network charges. If both machines run for all 720 hours of a 30-day month, the same example becomes €372. These are sample prices.

Use the [Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) to compare regions, instance sizes and operating systems. After deployment, group actual spending by service or tag. If a budget alert fires, check the time period and identify which resource changed before committing to a discount.

## Can a Contributor create this VM?

Imagine a Contributor submits a deployment in an unapproved region. RBAC grants the create action, but Policy can deny this particular request. An audit policy would record noncompliance and allow the request. A policy initiative groups related definitions so they can be assigned together.

Now suppose the group has a CanNotDelete lock. The VM can be updated, but deletion is blocked even for an Owner until someone with permission removes the lock. Locks inherit down the hierarchy. Locking a storage account does not protect individual blobs from data operations. Use blob protection features for that.

## Repeatable deployments

A declarative template describes the desired outcome. Parameters let you reuse it with different names and sizes. ARM resolves declared dependencies, such as a network interface that needs a subnet. Redeploying the same definition with fixed resource names should converge on the same configuration. A script that blindly creates a new random name every run behaves differently.

Arc brings an existing server under Azure management while it stays on site. Azure Migrate helps move it into Azure. Purview is relevant when the question asks where sensitive information lives across multiple data sources.

---

[Study guide](README.md) · [Monitoring and troubleshooting](07-monitoring.md)
