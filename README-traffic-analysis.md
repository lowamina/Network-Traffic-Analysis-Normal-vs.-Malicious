# 🔍 Network Traffic Analysis: Normal vs. Malicious

![Status](https://img.shields.io/badge/Status-Complete-success)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Tool](https://img.shields.io/badge/Tool-Wireshark-1679A7?logo=wireshark&logoColor=white)
![Tool](https://img.shields.io/badge/Tool-Nmap-214478?logo=nmap)
![Focus](https://img.shields.io/badge/Focus-Blue%20Team%20%7C%20Threat%20Detection-blue)
![License](https://img.shields.io/badge/License-MIT-green)

> A hands-on **threat-detection** lab comparing normal network traffic against two kinds of port scan at the packet level in Wireshark — learning to recognise the fingerprints that separate benign activity from an attacker's reconnaissance.

---

## ⚠️ Ethical Notice

> All traffic in this lab was generated and captured on **my own Kali Linux machine**, scanning **only the local loopback interface (127.0.0.1)**. No external host or network was scanned at any point.
> Port-scanning a system you do not own or are not authorized to test is **illegal** (Sri Lanka **Computer Crimes Act No. 24 of 2007**) and unethical. This lab is for **defensive learning** — recognising attack traffic in order to detect it.

---

## 📋 Table of Contents
1. [Objective](#-objective)
2. [Why This Matters](#-why-this-matters)
3. [Tools & Setup](#-tools--setup)
4. [Part 1 — Normal Traffic](#-part-1--normal-traffic)
5. [Part 2 — SYN (Stealth) Scan](#-part-2--syn-stealth-scan)
6. [Part 3 — Full-Connect Scan](#-part-3--full-connect-scan)
7. [Part 4 — Telling the Two Scans Apart](#-part-4--telling-the-two-scans-apart)
8. [Detection Signatures](#-detection-signatures)
9. [Key Takeaways](#-key-takeaways)
10. [Skills Demonstrated](#-skills-demonstrated)

---

## 🎯 Objective

To capture and analyse three kinds of traffic — **normal** (a legitimate TCP connection), a **SYN scan**, and a **full-connect scan** — and identify the **packet-level fingerprints** that let a defender tell benign traffic from reconnaissance, and even tell the two scan types apart.

**Learning goals:**
- Read the TCP 3-way handshake in a normal connection
- Recognise the signature of a port scan (one source, many ports, no data)
- Distinguish a **SYN (stealth) scan** from a **full-connect scan** in a capture
- Use Wireshark display filters to turn thousands of packets into a clear story

---

## 💡 Why This Matters

Most intrusions begin with **reconnaissance** — the attacker scans the target to find open ports and services (the first stage of the kill chain). A defender who can **spot a scan in the traffic** catches the attack at its earliest point. This lab builds exactly that skill.

---

## 🧰 Tools & Setup

| Tool | Role | Pre-installed on Kali? |
|------|------|------------------------|
| **Wireshark** | Capture & analyse packets | ✅ Yes |
| **Nmap** | Generate the scan (attack) traffic | ✅ Yes |
| **Python http.server** | A local service to connect to | ✅ Yes |
| **Loopback (lo)** | The "target" — our own machine | ✅ Built-in |

> **Fully offline** — no internet or second machine needed. All traffic is captured on the **loopback interface** against our own machine, keeping everything self-contained and legal.

---

## 🟢 Part 1 — Normal Traffic

Start a local service, then make one clean connection to it:
```bash
# Terminal 1 — start a web server
python3 -m http.server 8000

# Terminal 2 — make a normal request
curl http://127.0.0.1:8000
```
Capture on **Loopback: lo**, filter `tcp.port == 8000`.

![Normal TCP handshake and HTTP exchange](images/02-normal-handshake.png)

**What a normal connection looks like:**
```
34908 → 8000  [SYN]       "can we connect?"
8000 → 34908  [SYN, ACK]  "yes"
34908 → 8000  [ACK]       "confirmed"   ← handshake COMPLETE
GET / HTTP/1.1            the request
HTTP/1.0 200 OK (text/html)  REAL DATA transferred
[FIN, ACK]...            graceful close
```

🚩 **Normal fingerprint:** a **completed** handshake to **one** port, followed by **real data**, then a graceful close. Only ~2 SYN packets total.

---

## 🔴 Part 2 — SYN (Stealth) Scan

```bash
sudo nmap -sS 127.0.0.1
```
Capture on loopback, filter `tcp.flags.syn == 1`.

![SYN scan flooding many ports](images/03-syn-scan-flood.png)

**What the SYN scan looks like:**
```
41064 → 199   [SYN]   →  199 → 41064  [RST, ACK]   (closed)
41064 → 80    [SYN]   →  80 → 41064   [RST, ACK]   (closed)
41064 → 1720  [SYN]   →  1720 → 41064 [RST, ACK]
41064 → 22    [SYN]   →  22 → 41064   [RST, ACK]
...~2000 more, microseconds apart
```

🚩 **Scan fingerprint:** **one source → many ports → rapid burst → no completed handshakes, no data.** ~2000 SYN packets vs ~2 in normal traffic. On open ports, a SYN scan sends **RST** after the SYN-ACK — it never completes the handshake ("half-open"), which is why it's stealthier.

---

## 🟠 Part 3 — Full-Connect Scan

```bash
sudo nmap -sT 127.0.0.1
```
Capture on loopback, filter `tcp`.

![Full-connect scan with varying source ports](images/04-full-connect-scan.png)

Same flood (one host → ~1000 ports), but this scan uses the operating system's `connect()` call, so on **open** ports it **completes** the full handshake (SYN → SYN,ACK → **ACK**) before tearing it down — noisier and logged by the target.

---

## 🔑 Part 4 — Telling the Two Scans Apart

The sharpest finding of the lab: **the source ports reveal which scan it is.**

| | **SYN scan (`-sS`)** | **Full-connect scan (`-sT`)** |
|---|---------------------|-------------------------------|
| Source port | **one** fixed port for all probes (e.g. 41064) | a **different** port per probe (42918, 55026, 39036…) |
| Why | nmap crafts **raw packets** itself | nmap uses the **OS connect()** → a new ephemeral port each time |
| On open ports | SYN → SYN,ACK → **RST** (half-open) | SYN → SYN,ACK → **ACK** (completed) |
| Stealth | stealthier | noisier / logged |

```
Single source port across all probes  → raw SYN scan (-sS)
Different source port per probe        → full-connect scan (-sT)
```

This lets a defender not just say *"a scan is happening"* but *"this is a full-connect scan"* — reading intent from the packets.

---

## 🛡️ Detection Signatures

How a defender (or an IDS like **Snort**) flags a scan:

- **Many ports, one source, short time window** → classic scan signature
- **High ratio of SYN packets to completed handshakes** → half-open scanning
- **Many RST responses** in a burst → ports being probed and rejected
- **Source-port pattern** → single fixed port (raw SYN) vs ephemeral ports (full-connect)
- Quick Wireshark filter to expose connection attempts:
  ```
  tcp.flags.syn == 1 and tcp.flags.ack == 0
  ```
  A flood of these from one host = a scan.

**Defensive responses:** IDS/IPS (Snort) scan detection + alerts, firewall rate-limiting, and tools like fail2ban to auto-block scanning sources.

---

## 💡 Key Takeaways

- **Normal traffic completes connections and moves data; scans don't** — they probe and abandon.
- **A scan's fingerprint** = one source → many ports → fast → no data.
- **Source ports distinguish the scan type** — fixed = SYN scan, ephemeral = full-connect.
- **Wireshark display filters** turn thousands of packets into a clear story — the single most useful blue-team skill.

---

## 🧰 Skills Demonstrated

`Packet Analysis` · `Wireshark` · `TCP/IP` · `Nmap` · `Port Scan Detection` · `Threat Detection` · `Blue Team Defense` · `Kali Linux`

---

## 📂 Repository Structure
```
traffic-analysis-lab/
├── README.md
├── LICENSE
└── images/
    ├── 01-theory-diagram.png
    ├── 02-normal-handshake.png
    ├── 03-syn-scan-flood.png
    └── 04-full-connect-scan.png
```

---

*Lab completed by **Lowamina Pigera** · [GitHub: @lowamina](https://github.com/lowamina)*
