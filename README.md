
Conversation with Gemini
Free open source software and cyber security tools

A strong, enterprise-grade security stack can be built using free and open-source software (FOSS). Below are the most widely trusted tools organized by their primary security function.

Network Security & Firewalls
pfSense CE: A free, open-source firewall and routing platform that runs on standard x86 hardware, virtual machines, and embedded systems.

Suricata: A high-performance network intrusion detection system (IDS) and intrusion prevention system (IPS).   
Reddit

Snort: An open-source IPS capable of real-time traffic analysis and packet logging.

Wireshark: The industry-standard packet analyzer for inspecting network traffic and troubleshooting protocols.

Nmap: A versatile network scanner for host discovery, port scanning, and analyzing TLS certificates using its scripting engine.

SIEM, Endpoint Security & Monitoring
Wazuh: An all-in-one security platform providing log aggregation, threat detection, and endpoint detection and response (EDR) capabilities.

Security Onion: A Linux distribution that packages several tools together to create a complete "SOC-in-a-box" for threat hunting and log management.   
Reddit

OSQuery: Allows you to query operating systems and endpoints like a relational database for system audits and threat hunting.   
Reddit

ClamAV: An open-source antivirus engine designed for detecting trojans, viruses, and other malware.   
Cisco Talos

Zabbix: An open-source monitoring solution for IT and OT observability.   
HelpNet Security

Application Security (AppSec) & Vulnerability Scanning
OpenVAS (Greenbone): A comprehensive vulnerability scanner used to identify weak points and misconfigurations across a network.   
Reddit

OWASP ZAP (Zed Attack Proxy): A Dynamic Application Security Testing (DAST) tool that finds web app vulnerabilities at runtime and integrates into CI/CD pipelines.

SonarQube: A Static Application Security Testing (SAST) tool that analyzes source code across more than 30 languages to catch bugs and security flaws.

Semgrep: A fast static analysis engine for finding OWASP Top 10 vulnerabilities and enforcing custom security rules.

TruffleHog: A secret scanner that searches code repositories for leaked credentials, API keys, and tokens.   
Orca Security

OWASP Dependency-Check: A Software Composition Analysis (SCA) tool that flags known CVEs in project dependencies.   
Orca Security

Penetration Testing & Digital Forensics (DFIR)
Metasploit Framework: A penetration testing platform containing exploit modules and payload generators to validate vulnerabilities.

sqlmap: An automated tool for detecting and exploiting SQL injection flaws in databases.

Velociraptor: An endpoint visibility tool tailored for digital forensics, incident response (DFIR), and targeted threat hunting.   
Reddit

Autopsy / The Sleuth Kit: A digital forensics platform used to analyze hard drives, recover deleted files, and investigate incidents.

theHarvester: An open-source intelligence (OSINT) tool included in Kali Linux that gathers subdomains, open ports, and email addresses during reconnaissance.   
Recorded Future

Compare Wazuh vs Security Onion for setting up a cybersecurity home lab, including hardware requirements and learning curve.

Wazuh and Security Onion are two of the most popular open-source platforms for building a cybersecurity home lab, but they serve different primary purposes. Wazuh is an endpoint-focused SIEM and XDR platform, while Security Onion is a network-focused "SOC-in-a-box" built for packet capture, intrusion detection, and threat hunting.

Quick Comparison
Feature	Wazuh	Security Onion
Primary Focus	Endpoint monitoring (EDR/XDR), log aggregation, FIM, vulnerability detection	Network Security Monitoring (NSM), full packet capture, IDS/IPS, threat hunting
Core Stack	Wazuh Manager, Wazuh Indexer (OpenSearch), Wazuh Dashboard	Suricata, Zeek, Stenographer, Elastic Stack (or OpenSearch), Kibana/SOC UI
Deployment	Lightweight Linux VM, Docker Compose, or all-in-one script	Dedicated ISO (bare metal or VM) with automated setup wizard
Minimum RAM	4–8 GB (all-in-one lab)	12–16 GB (Evaluation/Standalone lab)
Minimum CPU	2–4 vCPUs	4–8 vCPUs
Minimum Disk	50 GB+ SSD	200 GB+ SSD (packet capture grows fast)
Learning Curve	Moderate (XML rules, agent deployment, OpenSearch queries)	Steep (NSM concepts, Zeek/Suricata tuning, high resource/UI complexity)
Hardware Requirements for a Home Lab
Wazuh
Wazuh is notably lighter and easier to fit onto modest home lab hardware, such as an older desktop, mini PC, or a single Proxmox node.

Lab Minimum: 4 vCPUs, 8 GB RAM, 50 GB storage. (You can squeeze it onto 4 GB RAM for testing 1–2 agents, though OpenSearch will run tight.)

Comfortable Lab (5–15 endpoints): 4–8 vCPUs, 16 GB RAM, 100–250 GB NVMe/SSD.

Deployment Tip: Running the single-node Docker Compose setup or the official quickstart script on Ubuntu Server takes roughly 10–15 minutes.

Security Onion
Security Onion runs multiple heavy services simultaneously (packet capture, Zeek metadata extraction, Suricata IDS, and the search stack), which makes it much more demanding.

Lab Minimum (Evaluation / Replay only): 4 vCPUs, 12 GB RAM, 200 GB storage.

Recommended Standalone / Home Lab: 8+ vCPUs, 16–32 GB RAM, 500 GB+ SSD.

Network Requirement: To monitor live traffic rather than just replaying PCAP files, you need two network interfaces (NICs)—one for management and one connected to a SPAN/mirror port or network tap on your switch/router.

Learning Curve & Day-to-Day Experience
Wazuh
Easier Entry Point: Installing the server and deploying lightweight agents to Windows, Linux, or macOS endpoints is straightforward. You immediately get dashboards showing vulnerabilities, file integrity monitoring (FIM) alerts, and CIS benchmark compliance.

Where the Challenge Lies: Writing custom XML decoders/rules, tuning noisy Windows Event Logs, and mapping custom detections to MITRE ATT&CK take practice. Because you can start small with just one Linux VM and one Windows VM, it is easy to learn incrementally.

Security Onion
Steeper Learning Curve: Setting up a mirror port (especially across VLANs or virtual switches in Proxmox/ESXi) trips up many beginners before they even see their first alert. Once running, the UI gives you a massive amount of telemetry (Suricata alerts, Zeek conn/dns/http logs, and raw PCAPs).

Best Payoff: It teaches true Blue Team / SOC analyst workflows—pivoting from an alert to Zeek metadata to downloading the exact packet capture that triggered it.

Which One Should You Choose?
Choose Wazuh if: You have limited RAM/storage (8–16 GB), want to monitor your actual home devices/VMs via agents, and want to focus on host-based security, vulnerability scanning, compliance, and custom detection rules.

Choose Security Onion if: You have a beefier server (16–32 GB+ RAM, plenty of SSD space) and a managed switch capable of port mirroring, and you want to focus on network traffic analysis, Suricata/Zeek, and PCAP-level threat hunting.

The Ideal Combo: Many home lab builders start with Wazuh for endpoint visibility, and later add Security Onion on a separate sensor node—or simply forward Suricata logs directly into Wazuh's OpenSearch indexer to get network alerts without Security Onion's full overhead.

Everything

To cover the full picture of building a free, open-source cybersecurity lab using Wazuh and Security Onion together, here is the complete blueprint: architecture, hardware sizing, deployment steps, integrating the two, and the supporting FOSS tools that turn them into a full home SOC.

1. The Complete Open-Source Home SOC Architecture
Rather than choosing only one, the cleanest design uses each tool for its strength without duplicating heavy search clusters:

Perimeter / Network Layer: Firewall/router (pfSense CE or OPNsense) with a port mirror (SPAN) feeding raw traffic to a network sensor.

Network Visibility Layer: Suricata (IDS/IPS) + Zeek (network metadata). You can run these inside Security Onion (if you have the RAM/SSD) or as lightweight standalone sensors that ship JSON logs (eve.json) directly into Wazuh.

Endpoint & SIEM Layer: Wazuh (Manager + OpenSearch Indexer + Dashboard) receiving logs from lightweight agents on your Linux, Windows, and macOS machines—plus syslogs from your firewall and Suricata alerts.

Active Defense & Response: Fail2Ban (on exposed hosts), UFW (strict host firewalls), ClamAV (malware scanning), and Velociraptor (on-demand forensic collection when an alert fires).

2. Recommended Hardware Specs (Full Stack)
If you want to run everything simultaneously in a single Proxmox/virtualization host (or split across two compact systems):

Tier	CPU	RAM	Storage	Network	Best For
Lean / Single-Node (Wazuh + standalone Suricata)	4–6 cores	16 GB	250 GB NVMe/SSD	1–2 NICs	Most home labs; monitors endpoints + network alerts without full PCAP storage.
Full SOC (Wazuh + Security Onion Standalone)	8–12 cores	32–48 GB	500 GB–1 TB SSD	2+ NICs (1 Mgmt, 1 SPAN/Mirror)	Full Blue Team lab with PCAP retention, Zeek logs, and multiple target VMs.
3. Deployment Steps (End-to-End)
Step A: Deploy Wazuh (Single-Node All-in-One)
On an Ubuntu Server VM (4+ vCPU, 8+ GB RAM, 100 GB disk):

Bash
# Download and run the official Wazuh quickstart installer
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
Output: At the end of the run, it prints the Dashboard URL (https://<IP>) and generated admin credentials. Save those immediately.

Tip: If you prefer containers, Wazuh's official wazuh-docker repo provides a single-node Docker Compose stack that keeps upgrades and backups clean.

Step B: Enroll Endpoints
In the Wazuh Dashboard, go to Agents → Deploy new agent, choose your OS (Linux/Windows/macOS), enter the Wazuh Manager IP, and run the generated one-liner on each host. You will immediately get:

File Integrity Monitoring (FIM)

Vulnerability Detection (CVE mapping against installed packages)

Security Configuration Assessment (CIS benchmarks)

Step C: Add Network Visibility (Two Options)
Option 1: Lightweight (Suricata → Wazuh)
Install Suricata on a sensor VM or your router, enable eve.json output, and install the Wazuh Agent on that same host. Add this to /var/ossec/etc/ossec.conf on the sensor:

XML
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
Restart the agent (sudo systemctl restart wazuh-agent), and Suricata alerts will flow straight into your Wazuh dashboard with MITRE ATT&CK tags.

Option 2: Full Security Onion Sensor

Create a VM with 2 virtual NICs:

NIC 1 (Management): Standard LAN/management subnet with internet access for updates.

NIC 2 (Monitor): Attached to your switch's SPAN/mirror port (in Proxmox/ESXi, enable Promiscuous Mode on the virtual bridge).

Boot the Security Onion ISO, choose Evaluation or Standalone mode, assign NIC 1 for management and NIC 2 for sniffing, and let the setup script build Suricata, Zeek, and the SOC UI.

4. Tuning & Customizing (Where the Real Value Is)
Default installs are noisy. Focus your first week on:

Suppressing Noise: Identify repetitive benign alerts (e.g., local backup scripts, DNS queries from smart devices) and write targeted exclusion rules in /var/ossec/etc/rules/local_rules.xml rather than disabling entire rule groups.

File Integrity Monitoring (FIM): Point Wazuh's <syscheck> directly at critical config paths (/etc, SSH configs, cron directories, or app folders) with realtime="yes" so unexpected changes alert immediately.

Firewall / Syslog Ingestion: Point pfSense/OPNsense remote syslog to Wazuh (UDP/TCP 514 or via a dedicated listener) to correlate blocked inbound probes with endpoint events.

Retention Policies: Configure OpenSearch Index State Management (ISM) policies to delete or snapshot logs older than 14–30 days so your SSD never fills up and crashes the indexer.

5. Complete Checklist of Supporting Free Tools
Pair your SIEM/NSM core with these zero-cost tools to round out every discipline:

Automation & Hardening: Lynis (local Linux security auditing), Ansible (repeatable endpoint hardening), UFW / nftables (strict egress/ingress rules).

Credentials & Secrets: Vaultwarden (self-hosted Bitwarden server in Docker) + KeePassDX (offline/local Android client) + TruffleHog (scan Git repos for accidental leaked keys).

Code & Container Security: Semgrep (SAST code scanning), Trivy (Docker image & filesystem CVE scanning), OWASP ZAP (web app testing).

Forensics & Malware: Velociraptor (deep endpoint triage), Autopsy (disk image analysis), Wireshark (deep packet inspection on exported PCAPs), ClamAV (signature malware scans).

Attack Simulation (Test Your Lab!): Atomic Red Team (run safe, mapped MITRE ATT&CK techniques on a test VM to verify that Wazuh and Suricata actually catch them).

6. Suggested 4-Week Roadmap
Week 1: Deploy Wazuh all-in-one, enroll 2–3 machines (e.g., one Linux host, one Windows/test VM), and review CIS compliance + vulnerability reports.

Week 2: Add Suricata (either standalone shipping eve.json to Wazuh, or Security Onion on a SPAN port) and verify live network alerts.

Week 3: Run 3–5 Atomic Red Team tests on an isolated VM and trace the resulting alerts across Wazuh and Suricata.

Week 4: Set up automated encrypted backups (configs, custom rules, dashboards), OpenSearch retention policies, and write at least two custom detection rules in local_rules.xml.

If you want to dive into a specific piece next—such as the exact Docker Compose file, Wazuh local_rules.xml templates, or Proxmox port-mirroring setup—let me know which part you're building first.

Build everything anonymous

To build your entire Wazuh + Suricata/Security Onion lab with maximum anonymity, zero outbound leakage, and local-first isolation, you shift from a standard connected home lab to an air-gapped / zero-trust ("one-way in, no-way out") deployment.

Here is the complete architecture, configuration blueprint, and operational workflow to keep the entire stack anonymous and off the grid.

1. Network Isolation & Traffic Architecture
The core rule for an anonymous lab is that no telemetry, update check, DNS query, or alert leaves your local network directly.

Offline / Host-Only Management Bridge: Run your Wazuh Manager, OpenSearch Indexer, and Dashboard on an internal, non-routed VLAN or virtual bridge (e.g., 10.10.10.0/24) with no default gateway.

Default-Deny Egress Firewall: Lock down every host and VM using UFW or nftables so outbound traffic is blocked by default, allowing only explicitly defined internal lab ports (e.g., 1514/tcp for Wazuh agent comms, 1515/tcp for enrollment).

Passive Network Sensor (One-Way In): Connect your Suricata/Security Onion sniffing NIC to a mirror/SPAN port with no IP address assigned (ip link set eth1 up promisc on). It can receive every packet on the wire without being able to transmit a single packet back.

Tor / VPN Proxy for External Fetches Only: When you legitimately need rule updates (Suricata ET Open rules, Wazuh vulnerability feeds, container images), route those downloads through a single isolated "Staging/Fetch" VM running over a Tor gateway or a privacy-focused, no-log WireGuard VPN—then verify SHA-256 checksums and move the packages inward over an internal-only share or USB sneakernet.

2. Hardening the Core Stack for Anonymity
Disable Telemetry & External Phone-Homes
Wazuh Vulnerability Detection / Feeds: Download offline CVE feeds via your staging VM rather than letting the Wazuh Manager query public servers directly.

OpenSearch / Dashboards: Disable any external cluster health or update checks in opensearch_dashboards.yml:

YAML

Tree

Code
telemetry.enabled: false
telemetry.optIn: false
newsfeed.enabled: false
Suricata: Disable automated online rule updates (suricata-update) on the sensor itself. Update rules manually by copying verified rule tarballs into /var/lib/suricata/rules/.

DNS Leak Prevention: Run a local recursive resolver (like Unbound) or point lab VMs to /etc/hosts entries only. Block port 53 outbound on the firewall so no container or OS can leak DNS queries to ISP or public resolvers.

Host & Storage Anonymity
Full-Disk Encryption (LUKS): Encrypt the underlying Proxmox/host drives and VM disks with LUKS2 so powered-down hardware reveals nothing.

RAM-Only / Ephemeral Logs (Optional): For maximum operational security on target/test VMs, route temporary logs to tmpfs (RAM) so nothing persists across reboots.

MAC Address Randomization: Randomize virtual NIC MAC addresses on lab VMs and Wi-Fi/USB adapters (macchanger -r <interface>).

3. Minimal Zero-Trust Deployment Script (docker-compose.yml Pattern)
When deploying Wazuh locally with no internet exposure, use an internal-only Docker network (internal: true):

YAML

Tree

Code

services
:

Copy path

wazuh.manager
:

Copy path
image
:
wazuh/wazuh-manager:latest

Copy path
restart
:
unless-stopped

Copy path

networks
:
1 item

Copy path

ports
:
3 items

Copy path

wazuh.indexer
:

Copy path
image
:
wazuh/wazuh-indexer:latest

Copy path
restart
:
unless-stopped

Copy path

networks
:
1 item

Copy path

wazuh.dashboard
:

Copy path
image
:
wazuh/wazuh-dashboard:latest

Copy path
restart
:
unless-stopped

Copy path

networks
:
1 item

Copy path

ports
:
1 item

Copy path

networks
:

Copy path

soc-internal
:

Copy path
driver
:
bridge

Copy path
internal
:
true

Copy path
(Pre-pull these images on your staging machine, run docker save, verify hashes, and load them offline with docker load on the air-gapped host.)

4. Host-Level Lockdown (UFW Rules)
Run this on your Wazuh/SOC host to enforce strict local-only access:

Bash
# Default policy: deny everything in and out
sudo ufw default deny incoming
sudo ufw default deny outgoing

# Allow loopback
sudo ufw allow in on lo
sudo ufw allow out on lo

# Allow internal SOC subnet only (adjust to your VLAN)
sudo ufw allow from 10.10.10.0/24 to any port 1514 proto tcp  # Wazuh agents
sudo ufw allow from 10.10.10.0/24 to any port 1515 proto tcp  # Agent enrollment
sudo ufw allow from 10.10.10.0/24 to any port 443 proto tcp   # Local Dashboard

sudo ufw enable
5. Local Verification & Hygiene Checklist
Internal TLS Only: Generate your own local Certificate Authority (using openssl or Caddy internal TLS) instead of Let's Encrypt so no domain names or certificates are ever logged to public Certificate Transparency (CT) logs.

No Personal Metadata: Use generic, non-identifying hostnames (node-01, sensor-01, vault-01) and local-only accounts across every VM, SSH key, and certificate.

Backups: Archive your Wazuh configs, custom local_rules.xml, and Suricata rules using zstd compression, encrypt with age or GPG, and sign with a local SHA-256 manifest before storing offline.

Write a complete nftables default-deny egress firewall configuration for a Proxmox/Linux cybersecurity lab host that prevents all DNS and outbound leaks.

Below is a complete, production-ready nftables configuration designed for a Proxmox VE / Linux cybersecurity lab host running a default-deny egress policy, strict DNS-leak prevention (blocking UDP/TCP 53, DoT 853, and known DoH/proxy bypasses), and isolated internal SOC/VM routing.

Lockout & Cluster Safety Warning
Applying a default-deny input/forward/output ruleset over SSH or a Proxmox cluster link can immediately sever remote management. Always test from the local console or stage a 120-second rollback timer (systemd-run or at) before persisting. If this host is part of a Proxmox cluster (Corosync), explicitly allow Corosync UDP/TCP ports between cluster nodes before enabling.

Complete /etc/nftables.conf
Save this to /etc/nftables.conf. Adjust the define variables at the top to match your management bridge (vmbr0), isolated SOC VLAN/subnet (10.10.10.0/24), and admin workstation IP before loading.

Code snippet
#!/usr/sbin/nft -f

flush ruleset

# --- Lab Topology Definitions (Edit
# Rattle

Research preview. Not maintained and not accepting contributions.

> [!WARNING]
> Rattle is not security audited, so it should not be used for deployment or verification of untrusted or malicious code.

Rattle is a Rust-like, dependently-typed language with the following goals:

- **Correctness**: Rattle enables end-to-end verification of general-purpose programs, all the way down to their executable's bytes running on the target processor. It includes memory safety by default but scales up to functional correctness proofs of large systems, and it clearly states its assumptions on its environment.
- **Fast compilation**: Rattle aims for 10x faster debug builds than Rust and fast incremental builds, with less than 100ms from an edit to a binary in incremental mode.
- **Fast binaries**: Rattle is as expressive as Rust and is suitable for low-level systems programming, from OS kernels and drivers to language runtimes to distributed systems. It has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.

We built Rattle to enable the development of high-performance, general-purpose programs with strong correctness guarantees and a relatively small trusted codebase. Our design of Rattle is intended to scale to large codebases and with increasing model intelligence, where smarter models can assist with mechanizing the proofs for increasingly complex implementations. We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.

This repository contains several major artifacts:

| Folder | Contents |
|---|---|
| [`rattle/`](rattle/README.md) | The Rattle language: its compiler, program logic, standard library and examples |
| [`antt/`](antt/README.md) | AnTT, the dependent type theory and proof assistant in which contracts and proofs are written |
| [`x86-model/`](x86-model/README.md) | A formal model of x86 processors and Linux processes, in both Lean and AnTT |

## Overview

Rattle functions are annotated with `requires` and `ensures` contracts, which are expressed in AnTT. For example, this accessor of [a `Vec`](rattle/tests/programs/vec/vec/src/lib.rt) has no bounds check, since each caller proves that the index is in bounds.

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

Rattle has fully defined formal semantics on its MIR, the compiler's intermediate representation, and a function's contracts are lifted into proof obligations over its MIR. The compiler then lowers MIR into an x86 Linux executable via its verified backends, and each backend has to prove that it preserves the original program's semantics. Because the surface language does not currently have defined semantics, the frontend's compilation of Rattle source to MIR is trusted. 

The compiler itself is [bootstrapped directly from AnTT](rattle/README.md#bootstrapping). See [the threat model](rattle/docs/THREAT_MODEL.md) for more details.

## Demos

### Rattle

- [A verified compiler](rattle/examples/exprc/README.md) from a small expression language to x86 executables. Its specification is just an interpreter, and its theorem is one line: when Linux loads and runs the bytes it emits, they print what the interpreter returns.
- [A verified zlib](rattle/examples/zlib/README.md) that decompresses whole files about 1.5x as fast as libdeflate, the fastest unverified library in our preliminary benchmark. Three implementations meet the same 500-line specification, and even the inline AVX-512 assembly is proved.
- [A verified ray tracer](rattle/examples/ray_tracer/README.md), proved from the physics over real numbers down to floating point, SIMD and threads. Its specification is proven to converge to the rendering equation, and the implementation is competitive with industry ray tracers on millions of shapes (preliminary).

### AnTT

- [Nearly all of Lean's Mathlib](antt/mathlib/README.md), as an AnTT library: over 230,000 theorems, translated and checked.
- [An existing Lean proof of the Generalized Riemann Hypothesis](antt/mathlib/README.md), based on Levent Alpöge's proof with Claude, and translated into 1.4 GB of AnTT proof terms and checked. The same checker that verifies your Rattle programs scales to research mathematics. Note that this proof has not been peer-reviewed yet.

### The formal x86 processor model

- [Linux boots on the model](x86-model/x86-examples/README.md), from reset to a shell on four processors. It can also boot a second Linux inside a virtual machine. The model is executable (in Lean) and complete enough to run a real kernel.
- [Full user-space applications](x86-model/x86-examples/README.md), such as GCC, Python, Java with its JIT, nginx and Doom run. Even Lean runs on the model, where it checks a proof about the model while running on the model.
- [A verified compiler for a small expression language in Lean](x86-model/x86-demo/README.md), the counterpart of the Rattle one, shows how to prove programs against the model.

## Getting Started

- To write Rattle programs, [build the compiler](rattle/README.md#building-from-source) and read [the guide](rattle/docs/GUIDE.md).
- To learn AnTT, read [the primer](antt/docs/primer.md).
- To work with an AI model, give it [the two skills](skills). They follow the Agent Skills format, so you can copy them into your tool's folder of skills.
- To run binaries on the x86 processor model, follow [its build instructions](x86-model/README.md#building) and look at [the demo applications](x86-model/x86-examples/README.md).

## Security considerations

[The threat model](rattle/docs/THREAT_MODEL.md) enumerates the trusted base, and lists known holes. [AnTT's README](antt/README.md#trusted-base) describes the proof checker's trusted base.

- AnTT and Rattle both have known holes, and there may be more. Please do not use either for production use cases.
- Bootstrapping the Rattle toolchain depends on AnTT, which is currently unverified, which then uses the Rust toolchain. Theorems about Rattle's compiler do not strictly carry over to the `rattle` executable since it statically links AnTT and musl.
- Our proofs end at a model of x86 and Linux, whose match with the real ones is tested, not proved. It makes assumptions about its environment, and nothing checks them at run time. For example, it assumes the processor and kernel have no bugs, no debugger is attached, and nobody (including the program itself) writes to its memory through `/proc`. See [the threat model summary](rattle/docs/THREAT_MODEL.md#the-machine) and the full lists of assumptions for [Linux](x86-model/x86-user/docs/CLAIM.md) and [the processor](x86-model/x86/docs/CLAIM.md).
- A check does not defend against hostile build files or forged caches. Do not share AnTT's or Bazel's cache with people or jobs that you do not trust.
- Rattle makes no guarantees for a program that's built without proofs.
- The scripts under `tools` and `tests` folders are for trusted input only.

## Open questions

- **Effects**: Contracts can say which system calls a function makes and whether it may panic or fail to terminate, but each statement has its own mechanism. Can we unify these with an effect system in the surface language?
- **Contract legibility**: How can we make contracts legible to human readers that aren't familiar with AnTT? And how can we design the "pit of success" for adopting formal methods?
- **Proving abort-freedom with stack and heap overflows**: Rattle's semantics model stack and heap overflows but currently don't provide a mechanism to rule them out. How should resource bounds look in contracts and get passed to the optimizing backend?
- **Proving liveness and constant time**: We can prove termination but can't show liveness or security properties around timing or side channels.
- **Proving FFI**: Calls to C take their declared contract as an axiom, and no theorem covers the resulting executable. Is there a way we can easily compose theorems across languages?
- **Rattle for kernel development**: Rattle is ideal for high assurance kernel development but needs a freestanding target, model of the hardware, and assembly stubs that don't conform to the calling convention.
- **More targets**: How should library crates be proven across multiple target architectures and operating systems? We currently only support x86-64 Linux with no glibc.
- **Scaling verification**: Rattle currently verifies a single userspace Linux process. How can it scale up to theorems for large distributed systems?
- **Incremental adoption**: How can we make it easy to incrementally adopt Rattle within an existing Rust crate graph as well as from other language ecosystems, like JavaScript, the JVM, and .NET?
- **Toolchain and package management**: Rattle currently assumes a monorepo-like setup driven by Bazel and doesn't provide any package registry.

## Acknowledgments

Rattle builds on decades of work from the programming languages community. We owe the most to:

- **Rust**: Rattle's syntax, type system, MIR, and standard library all follow Rust's, and our borrow checker follows Polonius. Our design for pinning comes from withoutboats's articles, especially Pinned Places (withoutboats, 2024).
- **RustBelt and its successors**: Our program logic builds on Iris (Jung et al., JFP 2018), RustBelt (Jung et al., POPL 2018), RustBelt Meets Relaxed Memory (Dang et al., POPL 2020), RustHornBelt (Matsushita et al., PLDI 2022), RefinedRust (Gäher et al., PLDI 2024) and its follow-up (Gäher et al., OOPSLA 2026), and Nola (Matsushita et al., PLDI 2025).
- **Semantics**: MIR's semantics draw on MiniRust, Miri (Jung et al., POPL 2026), Interaction Trees (Xia et al., POPL 2020), Choice Trees (Chappe et al., POPL 2023), and VIP (Lepigre et al., POPL 2022).
- **Termination and deadlock freedom**: We follow Deadlock-Free Channels and Locks (Leino et al., ESOP 2010), Modular Termination Verification (Jacobs et al., ECOOP 2015), and Ghost Signals (Reinhard et al., CAV 2021).
- **Verified compilation**: Our backend's proofs follow the papers on CompCert (Leroy, CACM 2009) and Concurrent CompCert (Cuellar et al., Princeton TR 2020), along with Sequential Reasoning for Optimizing Compilers under Weak Memory Concurrency (Cho et al., PLDI 2022).
- **Compilers and runtimes**: We take our approach to generics from Swift, many optimizations from LLVM, our compiler's data-oriented design from Zig, and our allocator's design from Mimalloc (Leijen et al., APLAS 2019).
- **Type theory**: AnTT implements Cartesian cubical type theory (Angiuli et al., MSCS 2021) with higher inductive types (Cavallo et al., POPL 2019). It draws on cooltt, redtt, Agda, and András Kovács's cctt and smalltt, and its libraries follow Lean and Mathlib.
- **Processor and memory modeling**: We implement a standard non-deterministic operational semantics that describe x86 processors. The instruction semantics are based on the Intel and AMD manuals, as well as on synthesis of observed experimental data, similar to Stratified Synthesis (Heule et al., PLDI 2016). We implement an x86-TSO memory model (Sewell et al., CACM 2010).

See [Rattle's related work](rattle/RELATED_WORK.md), [AnTT's sources](antt/docs/sources.md), and [the notices](NOTICE) for the full lists.

## License

Copyright 2026 Anthropic PBC

The code is under the [Apache License 2.0](LICENSE), except where a folder's `NOTICE` or license file says otherwise. [`NOTICE`](NOTICE) lists the notices for the work of others.
