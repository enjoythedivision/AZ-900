# AZ-900 | Storage and data transfer

## Storage

| Service | English |
| --- | --- |
| Blob Storage | Store objects such as photos, videos and backups in containers. Data Lake Storage adds a hierarchical namespace for analytics. |
| Azure Files | Mount a shared folder using SMB or NFS. |
| Queue Storage | Hold messages until a worker can process them, such as orders waiting for invoices. |
| Table Storage | Store structured NoSQL entities identified by partition and row keys. |
| Managed Disks | Provide block storage for VM operating systems and data. |

**Storage account**. Standard general-purpose v2 supports blobs, files, queues and tables. Premium accounts target specific workloads such as low-latency block blobs or file shares.

**Blob tiers**. Choose Hot for daily use, Cool for occasional reads and Cold for rare reads that still need immediate access. Archive is offline. Rehydrating a blob can take hours. Lower storage rates often come with higher retrieval charges and early deletion fees.

| Redundancy | English |
| --- | --- |
| LRS | Three copies at one physical location in the primary region. |
| ZRS | Synchronous copies across three availability zones in one region. |
| GRS | LRS in the primary region plus asynchronous replication to a second region. |
| GZRS | ZRS in the primary region plus asynchronous replication to a second region. |
| RA-GRS / RA-GZRS | Read the secondary copy before failover. Recent writes may still be in transit. |

Replication can copy an accidental deletion. Use backups or versioning when you need an earlier state.

## Data transfer

| Tool | English |
| --- | --- |
| AzCopy | Script bulk transfers from the command line. |
| Storage Explorer | Browse and copy data with a graphical desktop app. |
| Azure File Sync | Synchronize Windows Server folders with Azure Files and cache frequently used files locally. |
| Azure Migrate | Discover, assess and migrate existing workloads to Azure. |
| Azure Data Box | Ship large datasets on a physical device when the network is too slow. |

## Pick storage by how the application reads data

A photographer uploads originals through an HTTP API. Put them in a blob container. An editor needs to open a shared folder from Windows Explorer. Use an Azure Files share. An existing database on a VM expects a disk that the OS can format. Attach a managed disk. The word “file” alone is too vague to decide.

For blobs, the account provides a namespace, a container groups objects, and a blob holds the content. Block blobs suit ordinary documents. Append blobs suit logs that grow by adding entries at the end. Page blobs support random reads and writes, such as those used by virtual disks.

## Three independent decisions

1. **Access tier** controls the trade-off between storage and retrieval costs. A lifecycle rule can move ageing block blobs to cooler tiers. Check retrieval delay and minimum billable duration before archiving.

2. **Redundancy** determines where copies live. Synchronous replication waits for required copies before confirming a write. Asynchronous replication acknowledges the primary write first. If the primary region fails a moment later, the newest invoice may be missing in the secondary. RA adds read access there. It does not turn the secondary into a writable primary.

3. **Recovery** handles mistakes. Soft delete lets you recover supported deleted objects during a retention period. Versioning keeps earlier states when content changes. A second region alone cannot undo a mistaken overwrite.

## Is an online transfer realistic?

At 100 megabits per second, 10 terabytes take at least 800,000 seconds, about 9.3 days using decimal units. Multiply bytes by eight to get bits. Real transfers take longer. If the link is shared, compare that estimate with Data Box delivery and processing time. For a recurring nightly copy over a good link, script AzCopy instead.

---

[Study guide](README.md) · [Identity, access and security](05-security.md)
