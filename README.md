# AZ-900 | Microsoft Azure Fundamentals

[Ελληνικά με αναλυτική ύλη και τεστ](el/README.md) · [English study guide and practice test](en/README.md)

## Quick review / Σύντομη επανάληψη

[Microsoft exam guide / Οδηγός εξέτασης](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) · 20 July 2026 / 20 Ιουλίου 2026

| Topic | Ενότητα | Weight / Βαρύτητα |
|---|---|---|
| 1. Cloud concepts | Βασικές έννοιες του cloud | 25% έως 30% |
| 2. Azure architecture and services | Αρχιτεκτονική και υπηρεσίες του Azure | 35% έως 40% |
| 3. Management and governance | Διαχείριση και διακυβέρνηση | 30% έως 35% |

## 1. Cloud concepts / Βασικές έννοιες του cloud

An online shop needs extra servers for a weekend sale. With cloud computing, the team can rent computing power over a network, add servers on Friday and release them on Monday. The bill depends on what the team keeps running or stores.

Ένα ηλεκτρονικό κατάστημα περιμένει αυξημένη κίνηση το Σαββατοκύριακο λόγω προσφορών. Με το cloud μπορεί να νοικιάσει υπολογιστικούς πόρους μέσω δικτύου. Την Παρασκευή προσθέτει διακομιστές και τη Δευτέρα τους αποδεσμεύει. Όσο διατηρεί αποθηκευμένα δεδομένα, συνεχίζει να πληρώνει για τον χώρο που πιάνουν.

### Cloud models / Μοντέλα cloud

| Model | English | Ελληνικά |
|---|---|---|
| Public | A provider offers services to many customers. A small shop can launch quickly and keep its database private. | Ο πάροχος εξυπηρετεί πολλούς πελάτες. Ένα μικρό κατάστημα μπορεί να ξεκινήσει γρήγορα και να διατηρήσει τη βάση του ιδιωτική. |
| Private | One organization has exclusive use of the cloud infrastructure. This suits an organization that needs direct control over its hardware. | Ένας οργανισμός χρησιμοποιεί αποκλειστικά την υποδομή. Ταιριάζει όταν χρειάζεται άμεσο έλεγχο του εξοπλισμού. |
| Hybrid | Connected environments work together. The shop runs its website in Azure and keeps its warehouse system on site. | Το κατάστημα συνδέει το τοπικό σύστημα της αποθήκης με το ηλεκτρονικό κατάστημα που φιλοξενεί στο Azure. |

### Shared responsibility / Κατανομή ευθυνών

Microsoft protects the physical datacenter. You remain responsible for your data, accounts, access permissions and devices. To distinguish service models, ask who updates the operating system and who maintains the application.

Η Microsoft προστατεύει το φυσικό κέντρο δεδομένων. Εσύ παραμένεις υπεύθυνος για τα δεδομένα, τους λογαριασμούς, τα δικαιώματα πρόσβασης και τις συσκευές σου. Για να ξεχωρίσεις τα μοντέλα, σκέψου ποιος ενημερώνει το λειτουργικό σύστημα και ποιος συντηρεί την εφαρμογή.

| Model | English | Ελληνικά |
|---|---|---|
| IaaS · Infrastructure as a Service | Rent a VM. You patch the guest OS and maintain the app. Useful when you need a specific Windows version. | Νοικιάζεις μια εικονική μηχανή (VM). Ενημερώνεις το λειτουργικό της και συντηρείς την εφαρμογή. Βολεύει όταν χρειάζεσαι συγκεκριμένη έκδοση των Windows. |
| PaaS · Platform as a Service | Deploy your code to Azure App Service. Microsoft maintains the OS. You manage your code and settings. | Ανεβάζεις τον κώδικά σου στο Azure App Service. Η Microsoft φροντίζει το λειτουργικό και εσύ τον κώδικα και τις ρυθμίσεις. |
| SaaS · Software as a Service | Use a finished application such as Microsoft 365. You decide who can use it and what they can share. | Χρησιμοποιείς έτοιμο λογισμικό όπως το Microsoft 365. Ορίζεις ποιοι έχουν πρόσβαση και τι μπορούν να κοινοποιούν. |
| Serverless | Azure manages the servers. An Azure Function can resize each photo as it arrives. Billing depends on the hosting plan. | Το Azure διαχειρίζεται τους διακομιστές. Μια Azure Function μπορεί να αλλάζει το μέγεθος κάθε φωτογραφίας μόλις αυτή ανέβει. Η χρέωση εξαρτάται από το πρόγραμμα φιλοξενίας. |

### Demand and failures / Ζήτηση και βλάβες

| Term | English | Ελληνικά |
|---|---|---|
| Vertical scaling | Scale up by adding RAM to one VM. Scale down by choosing a smaller size. | Στην κατακόρυφη κλιμάκωση αλλάζεις το μέγεθος της ίδιας VM, π.χ. αυξάνεις τη μνήμη RAM. |
| Horizontal scaling | Scale out from two VMs to six. Scale in to two when traffic falls. | Στην οριζόντια κλιμάκωση αλλάζεις το πλήθος των VM. Από δύο πας στις έξι και μετά πάλι στις δύο. |
| Elasticity | Capacity follows demand in both directions, often automatically. | Οι διαθέσιμοι πόροι αυξάνονται και μειώνονται ανάλογα με τη ζήτηση, συχνά αυτόματα. |
| High availability | Keep checkout online if one server fails. An SLA states the provider's service commitments and conditions. | Το ταμείο συνεχίζει να λειτουργεί αν χαλάσει ένας διακομιστής. Η συμφωνία επιπέδου υπηρεσίας (SLA) ορίζει τι εγγυάται ο πάροχος και υπό ποιες προϋποθέσεις. |
| Reliability | The system works as expected and can recover after a failure. Test whether you can restore orders from backup. | Αξιοπιστία σημαίνει ότι το σύστημα λειτουργεί όπως αναμένεται και ανακάμπτει μετά από βλάβη. Δοκίμασε αν μπορείς να επαναφέρεις τις παραγγελίες από αντίγραφο ασφαλείας. |
| Predictability | Use past traffic and costs to estimate next month's capacity and bill. | Με βάση την κίνηση και τις χρεώσεις των προηγούμενων μηνών υπολογίζεις πόσους πόρους θα χρειαστείς και πόσο θα πληρώσεις. |
| Security, governance, manageability | Restrict access, enforce common rules and automate routine work across many resources. | Περιορίζεις την πρόσβαση, εφαρμόζεις κοινούς κανόνες και αυτοματοποιείς επαναλαμβανόμενες εργασίες σε πολλούς πόρους. |

## 2. Azure architecture and services / Αρχιτεκτονική και υπηρεσίες του Azure

### Geography / Πού βρίσκονται οι υποδομές

| Term | English | Ελληνικά |
|---|---|---|
| Datacenter | A physical facility with servers, networking, power and cooling. | Κτίριο με διακομιστές, εξοπλισμό δικτύου, παροχή ρεύματος και ψύξη. |
| Region | A geographic area with one or more datacenters. Check latency, data residency and service availability when choosing one. | Γεωγραφική περιοχή με ένα ή περισσότερα κέντρα δεδομένων. Πριν επιλέξεις, έλεγξε την καθυστέρηση δικτύου, τους περιορισμούς για την τοποθεσία των δεδομένων και τις διαθέσιμες υπηρεσίες. |
| Availability zone | One or more datacenters with independent power, cooling and networking within a region. Spread instances across zones to survive a zone outage. | Μία ή περισσότερες εγκαταστάσεις με ανεξάρτητη τροφοδοσία, ψύξη και δικτύωση μέσα στην ίδια περιοχή. Μοίρασε τις VM σε διαφορετικές ζώνες ώστε να αντέξει η εφαρμογή την απώλεια μιας ζώνης. |
| Region pair | Some regions are paired for services such as geo-redundant storage. Pairing alone won't move your whole app during an outage. | Ορισμένες περιοχές σχηματίζουν ζεύγη για υπηρεσίες όπως η γεωγραφική αντιγραφή δεδομένων. Για να λειτουργήσει ολόκληρη η εφαρμογή στη δεύτερη περιοχή χρειάζεται σχεδιασμός. |
| Sovereign regions | Separate cloud environments serve specific regulatory needs, as in Azure Government. | Απομονωμένα περιβάλλοντα cloud καλύπτουν ειδικές κανονιστικές απαιτήσεις, όπως στο Azure Government. |

### Resource hierarchy / Ιεραρχία πόρων

**Management group → Subscription → Resource group → Resource**

| Scope | English | Ελληνικά |
|---|---|---|
| Management group | Apply common rules across subscriptions. | Εφαρμόζεις κοινούς κανόνες σε πολλές συνδρομές. |
| Subscription | A boundary for billing, quotas and access management. | Συνδρομή με ξεχωριστή παρακολούθηση χρεώσεων, ορίων χρήσης και πρόσβασης. |
| Resource group | Group resources that you plan to deploy and delete together. They can be in different regions. | Ομαδοποιείς πόρους που θέλεις να δημιουργήσεις και να διαγράψεις μαζί. Μπορούν να βρίσκονται σε διαφορετικές περιοχές. |
| Resource | An individual item such as a VM or storage account. Each VM belongs to one resource group at a time. | Μεμονωμένος πόρος, όπως μια VM ή ένας λογαριασμός αποθήκευσης. Κάθε VM ανήκει σε μία ομάδα πόρων κάθε φορά. |

### Compute / Πού εκτελείται η εφαρμογή

| Service | English | Ελληνικά |
|---|---|---|
| Azure Virtual Machines | A VM needs a size, OS image, OS disk and network interface on a subnet in a virtual network. Public IP is optional. | Επιλέγεις μέγεθος, εικόνα λειτουργικού, δίσκο συστήματος και κάρτα δικτύου σε υποδίκτυο ενός εικονικού δικτύου. Η δημόσια IP είναι προαιρετική. |
| Virtual Machine Scale Sets | Manage a fleet of VMs and adjust the number automatically as demand changes. | Διαχειρίζεσαι πολλές VM μαζί και μπορείς να ρυθμίσεις αυτόματη αυξομείωση του αριθμού τους. |
| Availability sets | Spread VMs across fault domains and update domains to limit the impact of equipment failures and planned maintenance. | Κατανέμεις τις VM σε ομάδες με διαφορετικό εξοπλισμό (fault domains) και διαφορετικούς κύκλους συντήρησης (update domains). |
| Azure Virtual Desktop | Deliver Windows desktops or individual apps remotely. | Οι εργαζόμενοι χρησιμοποιούν από απόσταση επιφάνειες εργασίας Windows ή συγκεκριμένες εφαρμογές. |
| App Service | Host a website or API with a managed runtime. | Φιλοξενείς έναν ιστότοπο ή ένα API και το Azure διαχειρίζεται το περιβάλλον εκτέλεσης. |
| Containers | Package code with its dependencies. Containers share the host kernel. Container Instances runs a container group, Container Apps manages scaling, and AKS provides Kubernetes. | Πακετάρεις την εφαρμογή μαζί με τις βιβλιοθήκες της. Τα containers μοιράζονται τον πυρήνα του λειτουργικού του host. Το Container Instances εκτελεί ομάδες containers, το Container Apps αναλαμβάνει την κλιμάκωση και το AKS παρέχει Kubernetes. |
| Functions | Run code on a trigger, such as a timer or a new queue message. | Ένα συμβάν, όπως η άφιξη μηνύματος σε ουρά, ή ένα χρονοδιάγραμμα ενεργοποιεί τον κώδικα. |

### Networking / Δίκτυα

| Term | English | Ελληνικά |
|---|---|---|
| VNet and subnet | A virtual network provides private address space. Subnets divide it into smaller ranges, for example one for web servers and one for databases. | Το εικονικό δίκτυο παρέχει χώρο ιδιωτικών διευθύνσεων. Τα υποδίκτυα τον χωρίζουν σε μικρότερα τμήματα, π.χ. ένα για τους web servers και ένα για τις βάσεις δεδομένων. |
| VNet peering | Connect two VNets privately over Microsoft's network. | Συνδέεις ιδιωτικά δύο εικονικά δίκτυα μέσω του δικτύου της Microsoft. |
| Azure DNS | Host DNS records that map names to addresses and other destinations. | Φιλοξενείς εγγραφές DNS που αντιστοιχίζουν ονόματα σε διευθύνσεις και άλλους προορισμούς. |
| VPN Gateway | Connect an office to Azure through an encrypted tunnel over the internet. | Συνδέεις το γραφείο με το Azure μέσω κρυπτογραφημένης σήραγγας στο διαδίκτυο. |
| ExpressRoute | A provider supplies private connectivity to Microsoft outside the public internet. Encryption is a separate consideration. | Ο πάροχος προσφέρει ιδιωτική σύνδεση με τη Microsoft εκτός του δημόσιου διαδικτύου. Η κρυπτογράφηση χρειάζεται ξεχωριστή πρόβλεψη. |
| Public endpoint | A publicly addressable service endpoint can still require credentials and restrict networks. | Η υπηρεσία έχει δημόσια διεύθυνση και μπορεί να απαιτεί σύνδεση χρήστη ή να επιτρέπει μόνο συγκεκριμένα δίκτυα. |
| Private endpoint | Reach a service through a private IP in your VNet. Restrict its public endpoint separately if required. | Προσεγγίζεις την υπηρεσία μέσω ιδιωτικής IP στο VNet σου. Αν χρειάζεται, περιορίζεις χωριστά τη δημόσια πρόσβαση. |

### Storage / Αποθήκευση

| Service | English | Ελληνικά |
|---|---|---|
| Blob Storage | Store objects such as photos, videos and backups in containers. Data Lake Storage adds a hierarchical namespace for analytics. | Αποθηκεύεις αντικείμενα όπως φωτογραφίες, βίντεο και αντίγραφα ασφαλείας σε containers. Το Data Lake Storage προσθέτει ιεραρχική οργάνωση σε καταλόγους για ανάλυση δεδομένων. |
| Azure Files | Mount a shared folder using SMB or NFS. | Συνδέεις έναν κοινόχρηστο φάκελο μέσω SMB ή NFS. |
| Queue Storage | Hold messages until a worker can process them, such as orders waiting for invoices. | Τα μηνύματα περιμένουν σε ουρά μέχρι να τα επεξεργαστεί μια εφαρμογή, π.χ. για να εκδώσει τιμολόγια. |
| Table Storage | Store structured NoSQL entities identified by partition and row keys. | Αποθηκεύεις δομημένα δεδομένα NoSQL. Κάθε εγγραφή έχει κλειδί διαμερίσματος και κλειδί γραμμής. |
| Managed Disks | Provide block storage for VM operating systems and data. | Εικονικοί δίσκοι για το λειτουργικό και τα δεδομένα μιας VM. |

**Storage account**. Standard general-purpose v2 supports blobs, files, queues and tables. Premium accounts target specific workloads such as low-latency block blobs or file shares.

**Λογαριασμός αποθήκευσης**. Ο Standard general-purpose v2 υποστηρίζει blobs, αρχεία, ουρές και πίνακες. Οι λογαριασμοί Premium εξυπηρετούν ειδικές ανάγκες, όπως γρήγορη πρόσβαση σε block blobs ή κοινόχρηστα αρχεία.

**Blob tiers**. Choose Hot for daily use, Cool for occasional reads and Cold for rare reads that still need immediate access. Archive is offline. Rehydrating a blob can take hours. Lower storage rates often come with higher retrieval charges and early deletion fees.

**Βαθμίδες αποθήκευσης**. Διάλεξε Hot για καθημερινή χρήση, Cool για περιστασιακή ανάγνωση και Cold για σπάνια αλλά άμεση πρόσβαση. Στο Archive η επαναφορά ενός αρχείου μπορεί να πάρει ώρες. Όσο φθηνότερη είναι η αποθήκευση, τόσο περισσότερο μπορεί να κοστίζει η ανάκτηση ή η πρόωρη διαγραφή.

| Redundancy | English | Ελληνικά |
|---|---|---|
| LRS | Three copies at one physical location in the primary region. | Τρία αντίγραφα στην ίδια φυσική τοποθεσία της κύριας περιοχής. |
| ZRS | Synchronous copies across three availability zones in one region. | Σύγχρονη αντιγραφή σε τρεις ζώνες της ίδιας περιοχής. |
| GRS | LRS in the primary region plus asynchronous replication to a second region. | LRS στην κύρια περιοχή και ασύγχρονη αντιγραφή σε δεύτερη περιοχή. |
| GZRS | ZRS in the primary region plus asynchronous replication to a second region. | ZRS στην κύρια περιοχή και ασύγχρονη αντιγραφή σε δεύτερη περιοχή. |
| RA-GRS / RA-GZRS | Read the secondary copy before failover. Recent writes may still be in transit. | Διαβάζεις το αντίγραφο στη δεύτερη περιοχή πριν γίνει μετάπτωση. Οι τελευταίες αλλαγές ίσως δεν έχουν φτάσει ακόμη. |

Replication can copy an accidental deletion. Use backups or versioning when you need an earlier state.

Αν διαγράψεις κάτι κατά λάθος, η διαγραφή μπορεί να περάσει και στα αντίγραφα. Για να επιστρέψεις σε παλιότερη κατάσταση, χρειάζεσαι αντίγραφα ασφαλείας ή ιστορικό εκδόσεων.

### Data transfer / Μεταφορά δεδομένων

| Tool | English | Ελληνικά |
|---|---|---|
| AzCopy | Script bulk transfers from the command line. | Αυτοματοποιείς μαζικές μεταφορές από τη γραμμή εντολών. |
| Storage Explorer | Browse and copy data with a graphical desktop app. | Βλέπεις και αντιγράφεις δεδομένα μέσα από εφαρμογή με γραφικό περιβάλλον. |
| Azure File Sync | Synchronize Windows Server folders with Azure Files and cache frequently used files locally. | Συγχρονίζεις φακέλους του Windows Server με το Azure Files και κρατάς τοπικά τα αρχεία που χρησιμοποιείς συχνά. |
| Azure Migrate | Discover, assess and migrate existing workloads to Azure. | Καταγράφεις τα υπάρχοντα συστήματα, αξιολογείς τις ανάγκες τους και οργανώνεις τη μεταφορά τους στο Azure. |
| Azure Data Box | Ship large datasets on a physical device when the network is too slow. | Στέλνεις τα δεδομένα σε φυσική συσκευή όταν η μεταφορά μέσω δικτύου θα έπαιρνε υπερβολικά πολύ χρόνο. |

### Identity and security / Ταυτότητα και ασφάλεια

**Authentication** verifies who you are. **Authorization** determines what you can do. Signing in successfully doesn't mean you can delete a VM.

Η **ταυτοποίηση** επιβεβαιώνει ποιος είσαι. Η **εξουσιοδότηση** καθορίζει τι επιτρέπεται να κάνεις. Μπορεί να συνδεθείς κανονικά και να μην έχεις δικαίωμα διαγραφής μιας VM.

| Term | English | Ελληνικά |
|---|---|---|
| Microsoft Entra ID | Cloud directory for users, groups and applications. External identities let partners use their own accounts. | Κατάλογος χρηστών, ομάδων και εφαρμογών στο cloud. Οι εξωτερικοί συνεργάτες μπορούν να χρησιμοποιούν τους δικούς τους λογαριασμούς. |
| Entra Domain Services | Managed domain services for older apps that need domain join, LDAP or Kerberos. | Η Microsoft διαχειρίζεται τον τομέα για εφαρμογές που χρειάζονται ένταξη σε domain, LDAP ή Kerberos. |
| Single sign-on (SSO) | Sign in once to access several connected apps. | Συνδέεσαι μία φορά και αποκτάς πρόσβαση σε πολλές εφαρμογές. |
| MFA | Combine different factors, such as a password and a registered phone. Two passwords count as one factor type. | Συνδυάζεις διαφορετικούς παράγοντες, π.χ. κωδικό και δηλωμένο κινητό. Δύο κωδικοί ανήκουν στην ίδια κατηγορία. |
| Passwordless | Sign in with a passkey or Windows Hello. | Συνδέεσαι χωρίς κωδικό με passkey ή Windows Hello. |
| Conditional Access | Evaluate signals such as device status or location and require MFA or block access. | Ανάλογα με την κατάσταση της συσκευής ή την τοποθεσία, ζητάς επιπλέον επαλήθευση ή αποκλείεις την πρόσβαση. |
| Azure RBAC | Assign a role to an identity at a scope. Reader views resources, Contributor manages resources, Owner can also assign roles. | Αναθέτεις ρόλο σε χρήστη ή ομάδα για συγκεκριμένους πόρους. Ο Reader βλέπει τους πόρους, ο Contributor τους διαχειρίζεται και ο Owner μπορεί επιπλέον να αναθέτει ρόλους. |
| Zero Trust | Verify each request, grant minimum necessary access and assume a breach is possible. | Ελέγχεις κάθε αίτημα, δίνεις τα ελάχιστα απαραίτητα δικαιώματα και σχεδιάζεις με την παραδοχή ότι μπορεί να έχει ήδη γίνει παραβίαση. |
| Defense in depth | Combine controls at several layers, such as MFA, network filtering and data encryption. | Συνδυάζεις μέτρα σε πολλά επίπεδα, π.χ. MFA, φιλτράρισμα δικτύου και κρυπτογράφηση δεδομένων. |
| Defender for Cloud | Find security weaknesses, recommend fixes and detect threats on protected workloads. | Εντοπίζει αδυναμίες, προτείνει διορθώσεις και ανιχνεύει απειλές στα συστήματα που προστατεύει. |

## 3. Management and governance / Διαχείριση και διακυβέρνηση

### Costs / Κόστος

Buying servers upfront is capital expenditure (CapEx). Paying for cloud usage is usually operating expenditure (OpEx). A VM's size, region, runtime and licensing affect its price. Disks and outbound data transfers can add charges. A stopped VM that remains allocated can still incur compute charges. Deallocating it stops that compute charge, while retained disks still cost money.

Η αγορά διακομιστών είναι κεφαλαιουχική δαπάνη (CapEx). Η πληρωμή για χρήση υπηρεσιών cloud είναι συνήθως λειτουργική δαπάνη (OpEx). Το κόστος μιας VM εξαρτάται από το μέγεθος, την περιοχή, τις ώρες χρήσης και τις άδειες λογισμικού. Αν κλείσεις το λειτουργικό της, οι πόροι μπορεί να παραμένουν δεσμευμένοι και να χρεώνεσαι ακόμη. Με την αποδέσμευση (deallocate) σταματά η χρέωση για υπολογιστική ισχύ. Οι δίσκοι που κρατάς και η εξερχόμενη κίνηση μπορεί να χρεώνονται χωριστά.

| Option | English | Ελληνικά |
|---|---|---|
| Pay as you go | Pay for metered usage without a long commitment. Useful for a short trial. | Πληρώνεις ανάλογα με τη χρήση χωρίς μακροχρόνια δέσμευση. Ταιριάζει σε σύντομες δοκιμές. |
| Reservations / Savings plan | For steady use, commit to a specific eligible resource configuration or to an hourly amount of eligible compute spend for a discount. | Για σταθερή χρήση εξασφαλίζεις έκπτωση με δέσμευση για συγκεκριμένη διαμόρφωση πόρων (reservation) ή για ωριαία δαπάνη σε επιλέξιμες υπηρεσίες υπολογιστικής ισχύος (savings plan). |
| Spot VMs | Use spare capacity at a discount. Azure can reclaim it, so choose jobs that can restart. | Αξιοποιείς φθηνότερα την πλεονάζουσα δυναμικότητα. Το Azure μπορεί να τη χρειαστεί ξανά, οπότε η εργασία πρέπει να αντέχει διακοπές. |
| Pricing Calculator | Estimate a planned deployment before creating it. | Υπολογίζεις το αναμενόμενο κόστος πριν δημιουργήσεις τους πόρους. |
| Cost Management | Analyze actual costs, forecast spending and set budget alerts. A budget alert alone won't shut down a VM. | Αναλύεις χρεώσεις, προβλέπεις δαπάνες και ορίζεις ειδοποιήσεις προϋπολογισμού. Η ειδοποίηση από μόνη της δεν σταματά τη VM. |
| Tags | Label resources with key-value pairs such as Department=Sales. Resources don't automatically inherit group tags. | Βάζεις ετικέτες όπως Department=Sales για να χωρίζεις το κόστος ανά τμήμα. Οι πόροι δεν κληρονομούν αυτόματα τις ετικέτες της ομάδας. |

### Controls and deployment / Κανόνες και δημιουργία πόρων

| Tool | English | Ελληνικά |
|---|---|---|
| Microsoft Purview | Discover, classify and govern data, including sensitive personal information. | Εντοπίζεις, ταξινομείς και διαχειρίζεσαι δεδομένα, όπως ευαίσθητα προσωπικά στοιχεία. |
| Azure Policy | Audit or enforce resource rules, such as allowing deployments only in approved regions. | Ελέγχεις ή επιβάλλεις κανόνες, π.χ. να δημιουργούνται πόροι μόνο σε εγκεκριμένες περιοχές. |
| Resource locks | CanNotDelete allows changes but blocks deletion. ReadOnly also blocks changes. Locks apply to management operations. | Το CanNotDelete επιτρέπει αλλαγές αλλά εμποδίζει τη διαγραφή. Το ReadOnly εμποδίζει και τις αλλαγές. Τα κλειδώματα αφορούν πράξεις διαχείρισης του πόρου. |
| Azure portal / Cloud Shell | Manage resources visually in the portal or open a browser terminal with Bash or PowerShell. | Διαχειρίζεσαι πόρους από το γραφικό περιβάλλον του portal ή ανοίγεις τερματικό Bash ή PowerShell στον browser. |
| Azure CLI / Azure PowerShell | List VMs with az vm list in the CLI or Get-AzVM in PowerShell. Both support scripts. | Για λίστα των VM δίνεις την εντολή az vm list στο CLI ή Get-AzVM στο PowerShell. Και τα δύο υποστηρίζουν αυτοματισμούς με scripts. |
| Azure Arc | Manage supported servers and Kubernetes clusters on site or in other clouds through Azure. | Από το Azure διαχειρίζεσαι υποστηριζόμενους διακομιστές και συστοιχίες Kubernetes στις εγκαταστάσεις σου ή σε άλλα cloud. |
| Azure Resource Manager (ARM) | The management layer handles requests from the portal, command line and other tools. | Το επίπεδο διαχείρισης του Azure επεξεργάζεται αιτήματα από το portal, τη γραμμή εντολών και άλλα εργαλεία. |
| Infrastructure as code (IaC) | Describe the desired resources in a JSON ARM template or Bicep file. Reuse it to create matching test and production environments. | Περιγράφεις τους πόρους που θέλεις σε πρότυπο ARM με JSON ή σε αρχείο Bicep. Με το ίδιο αρχείο δημιουργείς αντίστοιχα περιβάλλοντα δοκιμών και παραγωγής. |

### Monitoring / Παρακολούθηση

| Question | Ερώτηση | Tool / Εργαλείο |
|---|---|---|
| Which VMs could we downsize to save money? | Ποιες VM μπορούμε να μικρύνουμε για οικονομία; | Azure Advisor |
| Is an Azure incident or planned maintenance affecting our subscriptions? | Υπάρχει βλάβη ή προγραμματισμένη συντήρηση στο Azure που επηρεάζει τις συνδρομές μας; | Azure Service Health |
| Where can we collect metrics and logs? | Πού συγκεντρώνουμε μετρικές και αρχεία καταγραφής; | Azure Monitor |
| Which errors appeared in the logs yesterday? | Ποια σφάλματα καταγράφηκαν χθες; | Log Analytics (KQL) |
| Can we notify the team if CPU usage exceeds 90% for five minutes? | Πώς θα ειδοποιηθεί η ομάδα αν η χρήση CPU ξεπεράσει το 90% για πέντε λεπτά; | Azure Monitor alerts |
| Which database call is slowing down checkout? | Ποια κλήση στη βάση καθυστερεί την ολοκλήρωση της αγοράς; | Application Insights |

## Practice / Ερωτήσεις επανάληψης

| # | English | Ελληνικά |
|---|---|---|
| 1 | A shop doubles the number of web servers. What kind of scaling is this? | Ένα κατάστημα διπλασιάζει τον αριθμό των web servers. Τι είδους κλιμάκωση εφαρμόζει; |
| 2 | A developer deploys a web API and wants Microsoft to patch the OS. Which service model fits? | Ένας προγραμματιστής ανεβάζει ένα web API και θέλει η Microsoft να ενημερώνει το λειτουργικό. Ποιο μοντέλο ταιριάζει; |
| 3 | Data must survive a zone failure and stay within one region. Which redundancy option fits? | Τα δεδομένα πρέπει να αντέχουν απώλεια ζώνης και να παραμένουν σε μία περιοχή. Τι επιλέγεις; |
| 4 | Reports are opened twice a year but must be available in seconds. Which online blob tier targets the least frequent access? | Οι αναφορές ανοίγουν δύο φορές τον χρόνο αλλά πρέπει να είναι διαθέσιμες σε δευτερόλεπτα. Ποια online βαθμίδα προορίζεται για την πιο αραιή χρήση; |
| 5 | An auditor needs to view the configuration of one resource group. What role and scope would you choose? | Ένας ελεγκτής χρειάζεται να δει τις ρυθμίσεις μίας ομάδας πόρων. Ποιον ρόλο θα του δώσεις και σε ποιο επίπεδο; |
| 6 | Even authorized developers must be prevented from creating VMs outside approved regions. Which tool enforces this? | Πώς εμποδίζεις ακόμη και τους εξουσιοδοτημένους προγραμματιστές να δημιουργούν VM εκτός εγκεκριμένων περιοχών; |
| 7 | Staff need to edit a VM but should be protected from deleting it accidentally. Which lock fits? | Η ομάδα πρέπει να μπορεί να αλλάζει μια VM χωρίς κίνδυνο να τη διαγράψει κατά λάθος. Ποιο κλείδωμα ταιριάζει; |
| 8 | Spending reached the budget today. Why is the app still running? | Σήμερα εξαντλήθηκε ο προϋπολογισμός. Γιατί συνεχίζει να λειτουργεί η εφαρμογή; |

<details>
<summary>Answers and explanations / Απαντήσεις με εξηγήσεις</summary>

1. **Scale out**. More instances mean horizontal scaling. Αυξάνεται το πλήθος των διακομιστών, άρα η κλιμάκωση είναι οριζόντια.
2. **PaaS**. The developer maintains the API and Microsoft manages the OS. Ο προγραμματιστής συντηρεί το API και η Microsoft το λειτουργικό.
3. **ZRS**. Copies span zones in one region. Τα αντίγραφα κατανέμονται σε ζώνες της ίδιας περιοχής.
4. **Cold**. Archive requires rehydration. Στο Archive θα έπρεπε να περιμένεις την επαναφορά.
5. **Reader** on that resource group. A subscription assignment would grant wider access. Ο ρόλος Reader στην ομάδα πόρων αρκεί. Στο επίπεδο συνδρομής θα έδινε ευρύτερη πρόσβαση.
6. **Azure Policy** with a deny effect. The rule checks the requested location. Η πολιτική ελέγχει την περιοχή και απορρίπτει το αίτημα αν παραβιάζει τον κανόνα.
7. **CanNotDelete**. ReadOnly would also prevent edits. Το ReadOnly θα εμπόδιζε και τις αλλαγές.
8. **Budget alert**. Stopping resources requires a separate action. Η ειδοποίηση ενημερώνει την ομάδα. Για τη διακοπή χρειάζεται ξεχωριστή ενέργεια.

</details>

[Microsoft Learn practice assessment / Δοκιμαστική εξέταση](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/)
