# AZ-900 | Cloud concepts

An online shop needs extra servers for a weekend sale. With cloud computing, the team can rent computing power over a network, add servers on Friday and release them on Monday. The bill depends on what the team keeps running or stores.

## Cloud models

| Model | English |
| --- | --- |
| Public | A provider offers services to many customers. A small shop can launch quickly and keep its database private. |
| Private | One organization has exclusive use of the cloud infrastructure. This suits an organization that needs direct control over its hardware. |
| Hybrid | Connected environments work together. The shop runs its website in Azure and keeps its warehouse system on site. |

## Shared responsibility

Microsoft protects the physical datacenter. You remain responsible for your data, accounts, access permissions and devices. To distinguish service models, ask who updates the operating system and who maintains the application.

| Model | English |
| --- | --- |
| IaaS · Infrastructure as a Service | Rent a VM. You patch the guest OS and maintain the app. Useful when you need a specific Windows version. |
| PaaS · Platform as a Service | Deploy your code to Azure App Service. Microsoft maintains the OS. You manage your code and settings. |
| SaaS · Software as a Service | Use a finished application such as Microsoft 365. You decide who can use it and what they can share. |
| Serverless | Azure manages the servers. An Azure Function can resize each photo as it arrives. Billing depends on the hosting plan. |

## Demand and failures

| Term | English |
| --- | --- |
| Vertical scaling | Scale up by adding RAM to one VM. Scale down by choosing a smaller size. |
| Horizontal scaling | Scale out from two VMs to six. Scale in to two when traffic falls. |
| Elasticity | Capacity follows demand in both directions, often automatically. |
| High availability | Keep checkout online if one server fails. An SLA states the provider's service commitments and conditions. |
| Reliability | The system works as expected and can recover after a failure. Test whether you can restore orders from backup. |
| Predictability | Use past traffic and costs to estimate next month's capacity and bill. |
| Security, governance, manageability | Restrict access, enforce common rules and automate routine work across many resources. |

## Who patches what?

Suppose a company moves its payroll software to Azure. Installing it on a VM gives the team administrator access to Windows. If Windows needs a security update, the team is responsible for making sure it gets installed, even when it uses an automation tool. Moving the code to App Service shifts operating system maintenance to Microsoft. Buying a payroll subscription shifts maintenance of the application too.

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical hosts and hypervisor | Provider | Provider | Provider |
| Guest OS | Customer | Provider | Provider |
| Application code | Customer | Customer | Provider |
| Data and user permissions | Customer | Customer | Customer |

Even in SaaS, your team must revoke access when an employee leaves. In PaaS, you still patch vulnerable libraries you include in your application. Network controls depend on the service and its configuration.

## How to read an SLA

A 30-day month has 43,200 minutes. At 99.9% availability, the remaining 0.1% is 43.2 minutes. At 99.99% it is 4.32 minutes. These figures illustrate the percentages. The actual agreement defines how outages count and which configurations qualify.

A second web server helps only if requests can reach it. If both servers depend on a single database that goes offline, checkout still fails. Trace the entire request before deciding whether the application can tolerate a failure.

## Capacity and billing

A VM costing €0.20 per hour runs for 100 hours. Compute costs €20. Two identical VMs running for 50 hours each cost the same. This example ignores disks, licenses and network traffic. With a consumption plan for Functions, the units can instead include executions and memory used over time. Serverless plans can also include reserved capacity.

---

[Study guide](README.md) · [Architecture and resource hierarchy](02-architecture.md)
