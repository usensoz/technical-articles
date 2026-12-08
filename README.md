# When a 20 GB VDS Loses 65% of Its Memory: A VMware Ballooning Case Study

**Author:** Umut Şensöz  
**Date:** December 8, 2026  
**Provider:** ViHyper  
**Environment:** Windows Server 2012 R2 / VMware ESXi

## Abstract

This case study documents recurring memory reclamation observed on my rented 20 GB virtual dedicated server (VDS), accompanied by severe performance degradation.

## Diagnostic findings

| Metric | Observed value |
| --- | ---: |
| Memory limit | 20,480 MB |
| Memory reservation | 0 MB |
| Memory ballooning | 13,311 MB |
| Hypervisor swap | 1,032 MB |

The reported balloon size represented approximately 65% of the configured memory capacity. During the incident, Windows Task Manager also failed to render its interface properly. This symptom alone does not establish its cause.

## Reproducing the diagnostics

On a Windows virtual machine with VMware Tools installed:

```powershell
$vm = "C:\Program Files\VMware\VMware Tools\VMwareToolboxCmd.exe"
& $vm stat balloon
& $vm stat memlimit
& $vm stat memres
& $vm stat swap
```

These commands report ballooning, the memory limit, reservation and hypervisor swap, respectively. They do not disclose other tenants' allocations or directly measure total host contention.

## Technical analysis

Memory ballooning is a legitimate VMware memory reclamation mechanism. Excessive ballooning can create guest memory pressure and affect application performance. The combination of substantial ballooning, zero reservation and hypervisor swapping warrants investigation.

Potential causes include physical host memory contention, memory overcommitment, resource pool restrictions or incorrect allocation policies. The exact host-side cause remains unverified.

## Advertised resource allocation

ViHyper's published VDS selection guide states that assigned resources are not allocated to other customers even when unused. Its Windows VDS page also describes resources as dedicated to the customer's server.

The observed memory reclamation raises questions about whether the delivered service matches those advertised characteristics. These measurements do not establish that the reclaimed memory was actually assigned to other customers or that misconduct was intentional.

## Requested resolution

I submitted a formal support request asking for:

- Full 20 GB memory reservation.
- Permanent remediation of excessive ballooning and swapping.
- A written root-cause analysis.
- Six months of complimentary service as a proposed goodwill remedy for recurring disruption.

The provider's technical explanation and final resolution were pending at the time of writing.

## Lessons for developers

Do not rely solely on the RAM capacity reported inside a guest operating system. Verify hypervisor-level resource statistics when available, track them over time, and keep independently verified backups of production workloads. Configured virtual memory capacity is not the same as a physical memory reservation.

## References

- [VMware/Broadcom: Impact of virtual machine memory and CPU resource limits](https://knowledge.broadcom.com/external/article/326270)
- [ViHyper: VDS selection guide](https://www.vihyper.net/en-iyi-vds.html)
- [ViHyper: Windows VDS](https://www.vihyper.net/windows-vds.html)

---

This article documents firsthand observations and technical measurements, not a finding of intentional misconduct or a definitive host-side root cause.