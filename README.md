<p align="center">
  <img src="terminal.svg" alt="sean@homelab:~$ whoami" width="860">
</p>

```console
sean@homelab:~$ tree -L 2 ~/homelab
```

```
homelab/                        # Proxmox on two repurposed machines
├── pfsense/                    # firewall/router VM, isolated LAN segment
├── pihole-unbound/             # network-wide DNS filtering + recursive DNSSEC resolver
├── tailscale/                  # remote access without opening ports
├── metasploitable2/            # the thing I'm allowed to break
├── siem/                       # ThinkServer TS140 + Wazuh, work in progress
└── TODO                        # a honeypot, VLANs, Suricata, a real pentest sandbox
```

| Repo | What it is |
|---|---|
| [Overview](https://github.com/homeslashsean/-HOMELAB-Overview) | Architecture, services and security posture of the whole lab |
| [pfSense segmentation](https://github.com/homeslashsean/-HOMELAB-pfSense-Network-Segmentation) | Firewall VM, NAT and an isolated LAN behind an existing router |
| [DNS privacy stack](https://github.com/homeslashsean/-HOMELAB-DNS-Privacy-Stack) | Pi-hole + Unbound, recursive resolution and DNSSEC |

```console
sean@homelab:~$ ls ~/uni
```

| Lab | Area |
|---|---|
| [Linux mail & DNS infrastructure](https://github.com/homeslashsean/-UNI-Linux-Mail-DNS-Infrastructure) | BIND9, Postfix, Dovecot, Roundcube on five Debian VMs |
| [Windows AD enterprise lab](https://github.com/homeslashsean/-UNI-WindowsAD-EnterpriseLab) | AD DS, GPOs, file server, bare-metal recovery |
| [Secure 802.1X wireless network](https://github.com/homeslashsean/-UNI-8021X-Secure-Wireless-Network) | VLANs, ACLs, WPA2-Enterprise with RADIUS, Nessus |
| [SQL injection detection with Wazuh](https://github.com/homeslashsean/-UNI-Wazuh-SQLi-Detection) | Blue team: catching a Juice Shop SQLi with a SIEM |
| [Digital forensics case](https://github.com/homeslashsean/-UNI-DigitalForensics-CaseInvestigation) | Autopsy on an encrypted disk image, timeline building |
| [Golf tournament database](https://github.com/homeslashsean/-UNI-SQL-Golf-Tournament-DB) | MySQL with views, a stored procedure and a trigger |

```console
sean@homelab:~$ cat /etc/motd
```

> Privacy is a feature, not a setting.
> My own machines run Debian, Mullvad, Unbound and SearXNG, and I like knowing exactly what leaves my network.

```console
sean@homelab:~$ which tools
```

`Proxmox` `pfSense` `Debian` `Windows Server` `Active Directory` `Cisco IOS` `Wazuh` `Autopsy` `Kali` `Nessus` `Wireshark` `Tailscale` `BIND9` `Postfix` `PowerShell` `Python`

```console
sean@homelab:~$ ping sean
```

Open to cybersecurity and infrastructure internships in Sweden for summer and fall 2027.

```console
sean@homelab:~$ logout
```
