# Yossef Habib
 
<a href="https://www.linkedin.com/in/yossef-habib/"><img alt="LinkedIn" src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://www.credly.com/badges/619c3266-d0ba-463d-bc1c-29e3f5884f19/public_url"><img alt="CompTIA Security+" src="https://img.shields.io/badge/-Security%2B-C8202F?&style=for-the-badge&logo=CompTIA&logoColor=white" /></a>
<img alt="CJIS Security and Privacy Awareness" src="https://img.shields.io/badge/-CJIS%20-1F3A5F?&style=for-the-badge&logoColor=white" />
<a href="https://www.youtube.com/@CyberJuice.403"><img alt="CyberJuice on YouTube" src="https://img.shields.io/badge/-CyberJuice-FF0000?&style=for-the-badge&logo=youtube&logoColor=white" /></a>

 
**Information security intern at a regional government agency, working toward detection and security engineering.**
 
At work I triage alerts, investigate incidents and create policies and app definitions on 800+ critical servers managing our allowlisting tool. At home I run a small SOC of my own: I attack my own machines, predict what the attack should leave in the logs, write the detection, prove it fires, and write down what it misses.
 
I also build local AI tools for security work, and I design them so the AI can read but can't act on its own.
 
---
 
## 🧪 The lab: [BaSingSe: AI Integrated SOC](https://github.com/yossefhabib/BaSingSe-SOC)
 
```mermaid
flowchart LR
    subgraph JB["JuiceBox: Hyper-V attack lab on my desktop"]
        KALI["Kali"]
        WIN["Windows 11 target"]
        DC["Windows Server 2022 DC"]
    end
    HOSTS["My desktop + Linux server"]
    subgraph BSS["BaSingSe: used ThinkCentre running Proxmox VE"]
        FW["OPNsense firewall"]
        CMK["Checkmk monitoring"]
        GL["Graylog SIEM"]
        IROH["Iroh: AI assistant, read-only"]
    end
    LLM[("Local model on my GPU")]
    DET["Detections"]
 
    KALI -->|"brute force / spray, isolated network"| WIN
    WIN -->|"Windows logs"| GL
    DC --> GL
    HOSTS -->|"host logs"| GL
    FW -->|"firewall logs"| GL
    CMK -->|"alert history + audit log"| GL
    IROH -->|"MCP queries"| GL
    IROH -.-> LLM
    GL --> DET
```
 
- **One $180 box, four VMs:** a used ThinkCentre M920q running Proxmox VE. The OPNsense firewall runs as a VM on the same box it routes for, next to Graylog, Checkmk (watching 7 hosts) and Iroh.
- **Five log sources in Graylog:** the firewall, the Windows lab VMs, my desktop, my Linux server, and Checkmk's alert history and audit log. About 90% of the raw firewall log was broadcast and multicast noise, so a Graylog pipeline splits each line into fields and drops the noise.
- **Locked down, and tested from the attacker's side:** the hypervisor sits only on an internal management network, and every admin path is a logged firewall forward from two named machines. From Kali, the firewall, the hypervisor and the management network all time out (checked with Nmap).
- **Iroh** is Hermes AI Agent querying Graylog through Graylog's MCP server with a read-only account. The model runs on my own GPU, so the logs never leave the house. 
- **A web console I built with AI help:** chat with Iroh, a live Checkmk dashboard, and a lab map that shows which parts of the lab have detection coverage. Demo videos are in the repo.
 
**Detections:** *BaSingSe Detections* <img alt="coming soon" src="https://img.shields.io/badge/coming_soon-lightgrey?style=flat-square" /> RDP brute force, password spray and more, each one tested in the lab and mapped to MITRE ATT&CK.
 
---
 
## 🤖 [JuiceBot](https://github.com/yossefhabib/JuiceBot-AI): a self-hosted AI video pipeline
 
Every morning at 05:00 my always-on Mac mini wakes my GPU desktop with Wake-on-LAN, and the two turn the day's top cybersecurity story into a narrated, animated YouTube Short for [CyberJuice](https://www.youtube.com/@CyberJuice.403). It uses only open models on my own hardware, with no paid AI at runtime.
 
- **Accuracy is checked in code:** every number, name and rule in the script is checked against the source articles, and the model is sent back to fix what's wrong
- **A human approves every video:** nothing publishes until I approve it from my phone
- **Nothing exposed:** each GPU service runs under its own least-privilege account, and remote access goes through Cloudflare Tunnel and Access with MFA, with zero ports forwarded
- **Stack:** n8n · Ollama (Qwen3 14B) · Chatterbox-Turbo · faster-whisper · ComfyUI (FLUX.1-schnell, LTX-2.3) · ffmpeg with NVENC · Telegram. Built with Claude Code as my coding agent.
 
---
 
## 📂 More projects
 
| Project | What it is |
|-|-|
| [MiniJuiceBox](https://github.com/yossefhabib/MiniJuiceBox) | A T2 Intel Mac mini turned into a 24/7 Ubuntu server running Kasm Workspaces and n8n, behind Cloudflare Tunnel + Zero Trust with no ports forwarded |
 
**Earlier builds, in the order I did them.** This is how the lab got to where it is now.
 
| Project | What it is |
|-|-|
| [Homelab Host Build](https://github.com/yossefhabib/HomelabWorkstationBuild) | Building and validating the Windows 11 Pro workstation that hosts the attack lab and the GPU work |
| [Kali on Hyper-V](https://github.com/yossefhabib/HyperVSetUp) | An isolated Kali VM with network segmentation and image verification |
| [Netconfig](https://github.com/yossefhabib/Netconfig) | An isolated Hyper-V network with static addressing across Windows and Linux VMs |
| [Active Directory](https://github.com/yossefhabib/Initial-AD-setup-) | An AD domain from scratch on Windows Server, with a joined Windows 11 client, users and groups |
| [Splunk](https://github.com/yossefhabib/Splunk) | Splunk with the Universal Forwarder and Sysmon on the first lab (since replaced by Graylog) |
 
---
 
## 📜 Certifications & education
 
- **CompTIA Security+ (SY0-701)** · February 2026 · [verify on Credly](https://www.credly.com/badges/619c3266-d0ba-463d-bc1c-29e3f5884f19/public_url)
- **Proofpoint Certified AI Agent Security Specialist** · 2026
- **CJIS Security and Privacy Awareness (Privileged Role)**
- **B.S., Cybersecurity** · Metropolitan State University · May 2026
 
---
 
## 🔜 Next up
 
- [ ] Publish BaSingSe Detections, starting with RDP brute force and password spray
- [ ] Kerberos password-guessing detection on the domain controller
- [ ] Let Iroh read Checkmk directly, read-only
- [ ] CompTIA CySA+
 
---
 
## 🧰 Tools
 
| Area | Tools |
|-|-|
| SIEM & detection | Graylog, Splunk, Sysmon, Winlogbeat / Filebeat, MITRE ATT&CK |
| EDR, response & vulnerability management | Cortex XDR, Cortex XSOAR, Microsoft Defender, ThreatLocker, Rapid7 InsightVM |
| Identity & email | Entra ID, Exchange Online, Proofpoint, Abnormal |
| Attack simulation | Kali Linux, Atomic Red Team, Hydra, NetExec, Nmap |
| Network & access | OPNsense, Strata Cloud Manager, Prisma Access Browser, Cloudflare Zero Trust, Wireshark |
| Infrastructure & monitoring | Proxmox VE, Hyper-V, VMware, Active Directory, Checkmk, Docker, Kasm Workspaces |
| AI & automation | Claude Code, Hermes Agent, MCP, Ollama, n8n, ComfyUI, FFmpeg, Telegram Bot API |
| OS & shell | Windows Server, Ubuntu, Linux, FreeBSD, PowerShell, Bash, Git |
 
---
 
📫 Happy to talk SOC work, detection engineering and homelabs. Reach me on [LinkedIn](https://www.linkedin.com/in/yossef-habib/).
 
