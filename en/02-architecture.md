# AZ-900 | Architecture and resource hierarchy

## Geography

| Term | English |
| --- | --- |
| Datacenter | A physical facility with servers, networking, power and cooling. |
| Region | A geographic area with one or more datacenters. Check latency, data residency and service availability when choosing one. |
| Availability zone | One or more datacenters with independent power, cooling and networking within a region. Spread instances across zones to survive a zone outage. |
| Region pair | Some regions are paired for services such as geo-redundant storage. Pairing alone won't move your whole app during an outage. |
| Sovereign regions | Separate cloud environments serve specific regulatory needs, as in Azure Government. |

## Resource hierarchy

**Management group → Subscription → Resource group → Resource**

| Scope | English |
| --- | --- |
| Management group | Apply common rules across subscriptions. |
| Subscription | A boundary for billing, quotas and access management. |
| Resource group | Group resources that you plan to deploy and delete together. They can be in different regions. |
| Resource | An individual item such as a VM or storage account. Each VM belongs to one resource group at a time. |

## Choose the failure you need to survive

1. **Hardware failure**. A rack can lose power. A fault domain groups equipment that shares dependencies such as power or a network switch. An availability set distributes VMs across fault domains.

2. **Planned maintenance**. An update domain groups machines that may restart together. Azure schedules planned updates to one update domain at a time in the set.

3. **Site outage**. Place instances in multiple zones. A zonal resource lives in a chosen zone. A zone-redundant service distributes copies across zones for you. Check support for the region and service tier.

4. **Regional outage**. Plan for a second region. Decide how to copy data, start the application and redirect traffic. Recovery time objective (RTO) describes how long the service may be down. Recovery point objective (RPO) describes how much recent data you can afford to lose, measured in time.

## Follow the scope

A university has a management group for research. Each lab has a subscription. Each experiment has a resource group. A policy assigned to the management group reaches all labs beneath it. A Reader assignment on one experiment gives visibility into that group's resources, including future additions. It gives no access to sibling groups by itself.

Deleting the experiment's resource group also deletes its resources if no protection blocks the operation. Keep a database used by several experiments in its own group. The group's region stores its metadata. Individual resources can use other regions.

---

[Study guide](README.md) · [Compute and networking](03-compute-network.md)
