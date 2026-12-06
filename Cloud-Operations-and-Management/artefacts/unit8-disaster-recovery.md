# Unit 8 – Disaster Recovery and Business Continuity in Microsoft Azure

The proposed disaster recovery scenario involves accidental deletion of application data following an administrator's configuration error. The protected environment is a document management application hosted on an Ubuntu Server 24.04 virtual machine in Microsoft Azure. The architecture consists of a Docker-hosted web application, a persistent data directory and a separate Azure Blob Storage repository containing encrypted backups. Restic is selected as the recovery tool because it supports snapshot-based backups and Azure Blob Storage integration (Restic, n.d.).

The design prioritises file recovery rather than complete infrastructure failover. Separating backup storage from the application server reduces the risk of losing both the original data and its recovery copies during a virtual machine failure. However, backup storage should use independent access permissions to prevent compromised application credentials from allowing attackers to delete recovery data.

Two objectives determine the effectiveness of the recovery strategy. Recovery Time Objective (RTO) defines the maximum acceptable duration of service disruption, while Recovery Point Objective (RPO) defines the point in time to which information must be recoverable following an incident (NIST, 2010).

An **RTO of 30 minutes** and an **RPO of 15 minutes** are proposed. These values are planning assumptions rather than requirements established through a business impact analysis. The strategy schedules encrypted Restic snapshots every 15 minutes, with hourly recovery points retained for 24 hours and daily recovery points for 30 days.

Following accidental deletion, the administrator would isolate the affected directory, identify the latest verified snapshot and restore the missing documents to a temporary location. File hashes would then be checked before restoring access to the application. This approach avoids immediately overwriting surviving data and allows the administrator to investigate whether additional corruption occurred.

The recovery sequence is allocated five minutes for incident detection, ten minutes for retrieving the backup, ten minutes for verifying restored files and five minutes for returning the application to service. This produces a theoretical recovery time of 30 minutes. Nevertheless, the estimate contains no contingency for network delays, large data volumes or failed integrity checks. The RTO therefore cannot be regarded as assured.

The RPO is similarly conditional. Fifteen-minute backups would limit potential data loss to approximately 15 minutes only if each scheduled backup completed successfully before the incident. Monitoring backup failures and periodically testing restoration are consequently essential.

During practical preparation, an Azure virtual machine was configured using an Azure for Students subscription. The selected configuration included Ubuntu Server 24.04, a Standard_B2ts_v2 instance and Standard SSD storage. However, deployment validation failed with the error `RequestDisallowedByAzure`, indicating that the West Europe region was restricted by the subscription's deployment policy. Azure Policy can enforce such location restrictions during resource provisioning (Microsoft, n.d.).

As a result, the virtual machine was not deployed, and no Restic backup or restoration test was executed. **Actual RTO and RPO values could not be measured.** Although the design establishes a recovery procedure, its effectiveness remains unverified.

This experience demonstrates a distinction between planning recovery and demonstrating operational resilience. Even a technically appropriate backup strategy depends on the availability of permitted cloud resources, reliable storage access and successful restoration testing.

The proposed Restic solution provides a reasonable foundation for file-level disaster recovery. However, achieving business continuity would require additional measures, including infrastructure reconstruction, secure backup retention and regular recovery exercises.

**Discussion question:** Should cloud deployment restrictions be treated as a disaster recovery risk in their own right, even when backup procedures are technically sound?

## References

Microsoft (n.d.) *Overview of Azure Policy*. Available at: https://learn.microsoft.com/en-us/azure/governance/policy/overview (Accessed: 6 December 2026).

NIST (2010) *Contingency Planning Guide for Federal Information Systems*. Special Publication 800-34, Revision 1. Gaithersburg, MD: National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-34r1 (Accessed: 6 December 2026).

Restic (n.d.) *Preparing a new repository*. Available at: https://restic.readthedocs.io/en/latest/030_preparing_a_new_repo.html (Accessed: 6 December 2026).
