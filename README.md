# Home SIEM Lab

A home lab for practicing detection engineering. A Wazuh server monitors Windows 10 and Ubuntu VMs. I run Atomic Red Team tests mapped to MITRE ATT&CK, review which alerts fire, and write custom Wazuh rules to cover the gaps.

## Lab environment

| Component          | Details                                |
| ------------------ | -------------------------------------- |
| SIEM               | Wazuh Manager 4.14.9 on Ubuntu 26.04.1 |
| Windows endpoint   | Windows 10 VM, Wazuh Agent 4.14.11     |
| Endpoint telemetry | Sysmon 15.22.0.0 (Windows)             |
| Attack simulation  | Atomic Red Team (Invoke-AtomicRedTeam) |
| Framework          | MITRE ATT&CK                           |
| Ubuntu endpoint    | Ubuntu VM monitored by a Wazuh agent   |


All testing is done in isolated lab VMs.

## Repository structure

```
home-siem-lab/
├── README.md
├── writeups/    detection write-ups (one per test)
└── images/      screenshots used in the write ups
```

## References

- [MITRE ATT&CK: T1053.005 Scheduled Task](https://attack.mitre.org/techniques)
- [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)
- [Wazuh documentation](https://documentation.wazuh.com/)
- [Sysmon (Microsoft Sysinternals)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
