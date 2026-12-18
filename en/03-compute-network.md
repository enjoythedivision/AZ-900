# AZ-900 | Compute and networking

## Compute

| Service | English |
| --- | --- |
| Azure Virtual Machines | A VM needs a size, OS image, OS disk and network interface on a subnet in a virtual network. Public IP is optional. |
| Virtual Machine Scale Sets | Manage a fleet of VMs and adjust the number automatically as demand changes. |
| Availability sets | Spread VMs across fault domains and update domains to limit the impact of equipment failures and planned maintenance. |
| Azure Virtual Desktop | Deliver Windows desktops or individual apps remotely. |
| App Service | Host a website or API with a managed runtime. |
| Containers | Package code with its dependencies. Containers share the host kernel. Container Instances runs a container group, Container Apps manages scaling, and AKS provides Kubernetes. |
| Functions | Run code on a trigger, such as a timer or a new queue message. |

## Networking

| Term | English |
| --- | --- |
| VNet and subnet | A virtual network provides private address space. Subnets divide it into smaller ranges, for example one for web servers and one for databases. |
| VNet peering | Connect two VNets privately over Microsoft's network. |
| Azure DNS | Host DNS records that map names to addresses and other destinations. |
| VPN Gateway | Connect an office to Azure through an encrypted tunnel over the internet. |
| ExpressRoute | A provider supplies private connectivity to Microsoft outside the public internet. Encryption is a separate consideration. |
| Public endpoint | A publicly addressable service endpoint can still require credentials and restrict networks. |
| Private endpoint | Reach a service through a private IP in your VNet. Restrict its public endpoint separately if required. |

## Choose a host from the requirements

A ticket agency has four applications. Match each one to the constraint that matters most.

1. The booking program installs a custom OS driver. Choose a **VM** for control over the OS. An image is the starting software configuration. The VM size determines CPU and memory. The OS disk keeps system files, while a separate data disk can hold transactions. Temporary local storage can be lost when the machine moves hosts.

2. The public website runs a supported web framework. **App Service** handles the web runtime. Its plan determines available compute resources. Multiple apps on one plan can share that capacity.

3. The supplier delivers an image with all the dependencies. A **container** starts an instance of that image. Choose Container Instances for a simple isolated run, Container Apps for a managed application that scales with events, or AKS if the team needs the Kubernetes API.

4. Every successful payment adds a message to a queue. A **Function** reads the message and sends the ticket. The queue absorbs bursts, so customers can finish paying while ticket emails wait their turn.

## Follow a network request

An employee at headquarters opens a private application in Azure. DNS resolves its name to a private address. The office router sends traffic through a site-to-site VPN to the VNet. An employee working alone from home could use a point-to-site VPN instead. ExpressRoute suits a business that requires a dedicated private route through a connectivity provider.

Inside the VNet, a network security group (NSG) can filter inbound and outbound traffic by source, destination, port and protocol. A subnet alone only divides the address space. A load balancer can distribute incoming connections across healthy VMs. A scale set can change how many VMs are available.

Peering A with B and B with C does not automatically connect A to C. For direct peering, use non-overlapping address ranges. A private endpoint solves a different problem. It gives a particular service, such as a blob endpoint, a private address in your subnet. DNS must resolve the service name correctly and the caller still needs permission.

---

[Study guide](README.md) · [Storage and data transfer](04-storage.md)
