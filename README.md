# InfraProctor

### Intelligent Infrastructure Proctoring for High-Stakes Examinations

---

## What is InfraProctor?

InfraProctor is a **real-time exam center monitoring and control platform** built for organizations that conduct high-stakes examinations — government recruitment exams, competitive entrance tests, certification programs, and institutional assessments.

It gives exam administrators **complete visibility and control** over every machine in the exam hall, from the moment a candidate sits down to the moment results are sealed.

Think of it as a **command center for your exam lab** — one dashboard, every machine, every event, in real time.

---

## The Problem We Solve

Exam centers today face a familiar set of challenges:

- Candidates plugging in USB drives or Bluetooth devices to sneak in material
- Unauthorized software running in the background — browsers, messaging apps, remote access tools
- Screen recording or screen sharing to leak questions
- No way to know what happened on a machine after the fact
- Manual checking is slow, inconsistent, and doesn't scale
- Existing solutions are either too expensive, too invasive, or too fragile

InfraProctor addresses all of these — without installing heavyweight agents, without requiring cloud connectivity, and without disrupting the exam workflow.

---

## How It Works

InfraProctor follows a simple three-part architecture:

```
  [Agent]  ──────  [Server]  ──────  [Dashboard]
  On each          Central            Admin's
  exam PC          controller         browser
```

**1. A lightweight agent** is installed on each exam machine. It runs silently as a Windows service, starts automatically, and requires no candidate interaction.

**2. A central server** receives data from all agents in real time over WebSocket connections. It stores everything locally and optionally mirrors to a central database.

**3. A web-based dashboard** gives administrators a live view of the entire exam hall — machine status, alerts, device changes, screenshots, and full control over policies.

The entire system runs **on your local network**. No internet required. No data leaves your premises.

---

## Core Capabilities

### Live Machine Monitoring

Every connected machine reports its status in real time — CPU usage, memory, uptime, and network state. The dashboard shows a **live grid** of all machines with color-coded status indicators:

- **Green** — Online and reporting normally
- **Red** — Offline or unresponsive
- **Yellow** — Pending approval (new machine, not yet authorized)

Administrators can see at a glance which machines need attention, and click any machine for detailed information.

### Device Change Detection

The moment a candidate plugs in a USB drive, connects a Bluetooth device, or attaches an external monitor, InfraProctor detects it and raises an alert.

The system takes a **baseline snapshot** of all connected devices at the start of each exam session. Any change from that baseline — added, removed, or modified — is logged with a severity classification:

| Severity | Example |
|----------|---------|
| **CRITICAL** | USB mass storage device connected |
| **HIGH** | Bluetooth adapter enabled, unknown USB device |
| **MEDIUM** | Monitor configuration changed |
| **INFO** | Keyboard or mouse swapped |

Every change is timestamped and tied to the specific machine and exam session.

### Unauthorized Software Detection

InfraProctor continuously monitors running processes against a configurable blocklist. If a candidate launches a browser, messaging app, remote access tool, or VPN client, the agent:

1. Detects the process immediately
2. Terminates it automatically
3. Logs the event with the process name and timestamp
4. Sends an alert to the dashboard

The default blocklist covers **40+ applications** including browsers (Chrome, Firefox, Edge), messaging (WhatsApp, Telegram, Discord), remote access (TeamViewer, AnyDesk), and VPN clients. Administrators can customize this list.

### Screen Recording Protection

InfraProctor actively scans for screen recording software — OBS, Bandicam, Camtasia, ShareX, Windows Game Bar, and **34 other known recording tools**. Detected recorders are terminated and reported.

It also monitors the Windows Game DVR registry setting and alerts if screen recording is enabled at the OS level.

### Clipboard Monitoring

The system tracks clipboard activity in real time. If a candidate copies text — from a browser, a file, or any application — the event is logged with a preview of the content.

In **block mode**, the clipboard is automatically cleared on every change, preventing copy-paste entirely during the exam.

### Network Connection Monitoring

InfraProctor baselines all active network connections at session start, then watches for new outbound connections. Any connection to an IP address not on the approved whitelist is flagged.

This catches:
- Candidates connecting to external servers
- Remote desktop sessions initiated after the exam starts
- VPN tunnels established during the session
- Any unauthorized network activity

### Window Focus Tracking

The system monitors which application window is in the foreground. If a candidate switches away from the exam application repeatedly, InfraProctor detects the pattern:

- **Single switch** — logged as informational
- **Frequent switching** (5+ times in 30 seconds) — escalated to a high-severity alert indicating possible Alt+Tab cheating behavior

### Anti-Tampering

InfraProctor detects attempts to circumvent monitoring:

- **Virtual machine detection** — identifies if the agent is running inside a VM (common bypass technique)
- **Remote desktop detection** — catches active RDP sessions
- **Debugger detection** — identifies if analysis tools are attached to the agent process
- **Analysis tool detection** — flags running instances of Wireshark, Fiddler, Process Monitor, and similar tools
- **Freeze overlay bypass detection** — if the screen lock overlay is dismissed or hidden, the server is immediately notified

---

## Exam Session Management

### Sessions with Precision Control

Each exam is organized as a **session** (we call them "sections"). Administrators can:

- **Create sessions** with a name and duration
- **Select specific machines** to include in the session
- **Schedule sessions** for future dates and times — the system auto-activates them
- **Run multiple sessions simultaneously** with different machine groups
- **Monitor each session independently** with dedicated real-time views

When a session starts, InfraProctor automatically:
1. Captures a device baseline on every machine in the session
2. Records a service baseline (which Windows services are running)
3. Begins monitoring all activity tied to that session

When a session ends:
1. All enforced policies are automatically restored to pre-exam state
2. A comprehensive report is generated
3. All data is preserved for audit purposes

### Device Groups

For exam centers with recurring setups (e.g., "Lab A — 30 machines", "Lab B — 25 machines"), administrators can save **device groups** — named collections of machines that can be selected with a single click when creating new sessions.

### Real-Time Session Monitoring

Clicking on an active session opens a **dedicated monitoring view** with five tabs:

- **Alerts** — Live feed of security alerts, filterable by severity and machine
- **Events** — Complete event log with category and severity badges
- **Devices** — Machine status cards showing CPU, RAM, and connection state
- **Screenshots** — Thumbnail gallery of captured screens with full-size viewer
- **Actions** — Bulk operations scoped to this session only

---

## Remote Control

### On-Demand Screenshots

Administrators can capture a screenshot from any machine at any time — individually or all machines in a session at once. Screenshots appear in the dashboard within seconds, with a full-size viewer for detailed inspection.

### Screen Freeze

With one click, administrators can **lock any machine's screen** with a fullscreen overlay. The freeze:

- Covers all monitors (multi-monitor aware)
- Blocks all keyboard input including Alt+Tab and Ctrl+Alt+Del
- Blocks all mouse input
- Disables Task Manager to prevent bypass
- Displays a custom message (e.g., "Please wait — proctor instruction in progress")
- Continuously re-asserts itself if dismissed (with tamper alert)
- Includes a **safety timeout** — if the server becomes unreachable, machines automatically unfreeze after 30 minutes to prevent permanent lockout

Freeze and unfreeze can be applied to individual machines, all machines in a session, or all machines globally.

### Policy Enforcement

Administrators can push **hardware and software policies** to exam machines:

| Policy | What It Does |
|--------|-------------|
| Block USB Storage | Disables USB mass storage devices (pen drives, external HDDs) |
| Block Bluetooth | Disables Bluetooth adapter |
| Block WiFi | Disables wireless network adapter |
| Block All USB | Disables all USB hub ports |

Policies are enforced at the OS level and **periodically re-asserted** to prevent circumvention. If a candidate manages to re-enable a blocked device, the agent detects and re-blocks it automatically.

Before any policy is applied, the system saves a **snapshot of the original state**. When the session ends, everything is automatically restored — the machine returns to its pre-exam configuration.

---

## Reporting and Audit

### Automated Trust Reports

At the end of every session, InfraProctor generates a **comprehensive trust report** that classifies each machine:

- **CLEAN** — No security concerns detected during the session
- **FLAGGED** — Minor anomalies that may warrant review
- **VIOLATION** — Significant policy breaches or suspicious activity

Each machine receives a **risk score (0–100)** based on the severity and frequency of detected events. The report includes:

- Session summary with start/end times and machine counts
- Per-machine breakdown with device baselines and changes
- Complete event and alert timeline
- Human-readable narrative descriptions of what happened
- Summary statistics across all machines

Reports are **digitally signed** using HMAC-SHA256 to prevent tampering. The signature can be verified at any time to confirm the report hasn't been altered.

### Tamper-Proof Audit Log

Every administrative action is recorded in a **cryptographically chained audit log**:

- Who performed the action
- What they did
- Which machine or session was affected
- When it happened
- From which IP address

Each audit entry is linked to the previous one through a SHA-256 hash chain — like a blockchain. If any entry is modified or deleted, the chain breaks and the tampering is immediately detectable.

The audit chain can be verified at any time from the dashboard.

### Report Verification

Generated reports carry a digital signature. Anyone with access to the report can verify its authenticity — confirming that the data has not been modified since generation. This is critical for dispute resolution and regulatory compliance.

---

## Security Architecture

### Encrypted Communication

All communication between agents and the server supports **TLS/SSL encryption** (WSS protocol). When configured with certificates:

- All data in transit is encrypted using industry-standard TLS
- The agent verifies the server's identity using a pinned CA certificate, preventing man-in-the-middle attacks
- No one on the network can intercept, read, or modify the data flowing between machines and the server

### Agent Authentication

Every agent must present a **pre-shared authentication token** when connecting to the server. Agents without the correct token are immediately rejected. This prevents unauthorized machines from joining the monitoring network.

New machines go through an **approval workflow** — they register as "pending" and must be explicitly approved by an administrator before they can participate in exam sessions.

### Dashboard Security

The admin dashboard is protected by multiple layers:

- **Password authentication** with PBKDF2-HMAC-SHA256 hashing (260,000 iterations with random salt) — passwords are never stored in plaintext
- **Two-factor authentication (2FA)** using TOTP — compatible with Google Authenticator, Microsoft Authenticator, and other standard apps
- **Rate-limited login** — 5 attempts per 5 minutes per IP address to prevent brute force
- **API rate limiting** — 100 requests per minute to prevent abuse
- **Automatic session timeout** — 30 minutes of inactivity triggers logout
- **Token revocation** — logging out immediately invalidates the session token
- **httpOnly secure cookies** — tokens cannot be accessed by client-side JavaScript
- **Security headers** — Content Security Policy, HSTS, X-Frame-Options, XSS protection, and more

### Role-Based Access

InfraProctor supports **multiple user accounts** with two role levels:

- **Admin** — Full access: manage users, manage machines, configure system, view audit logs
- **Proctor** — Monitoring access: view dashboards, capture screenshots, manage sessions

Administrators can create, disable, and delete user accounts, reset passwords, and toggle roles — all through the dashboard.

### Agent Binary Integrity

The agent computes a **SHA-256 hash of its own executable** on startup and reports it to the server. This allows administrators to verify that the agent binary running on each machine is authentic and hasn't been tampered with.

### Offline Resilience

If the network connection between an agent and the server is interrupted:

- The agent **buffers all events locally** in an AES-256-GCM encrypted SQLite database
- When connectivity is restored, buffered data is automatically synced to the server
- **No data is ever lost** — even during extended network outages
- The encryption key is derived using PBKDF2 with 480,000 iterations, following OWASP 2024 standards

### Data Retention

InfraProctor includes configurable **data retention policies** to manage storage and comply with data protection requirements:

| Data Type | Default Retention |
|-----------|------------------|
| Events | 90 days |
| Alerts | 90 days |
| Screenshots | 30 days |
| Audit Logs | 365 days |
| Device Changes | 90 days |
| Device Snapshots | 60 days |

Old data is automatically purged daily. Administrators can also trigger manual cleanup.

---

## Deployment

### Zero Internet Dependency

InfraProctor runs entirely on your **local area network**. No cloud services, no external APIs, no internet connectivity required. Your exam data never leaves your premises.

### Lightweight Footprint

- **Agent**: Single executable (~23 MB), installs as a Windows service, starts automatically on boot
- **Server**: Python application, runs on any Windows or Linux machine on the network
- **Dashboard**: Web-based, opens in any modern browser — no installation required for administrators
- **Database**: SQLite for local storage (zero configuration), with optional MySQL mirror for central data aggregation

### Simple Installation

A one-click **installer** handles everything on exam machines:
1. Copies the agent to Program Files
2. Registers it as a Windows service
3. Sets it to auto-start
4. Starts monitoring immediately

Administrators can also download the installer and agent directly from the server's built-in download page.

### Multi-Center Support

Each exam center runs its own InfraProctor server. All servers can sync to a **central MySQL database**, giving headquarters a consolidated view of exam activity across all centers.

---

## What Sets InfraProctor Apart

| Capability | InfraProctor | Typical Proctoring Tools |
|-----------|-------------|------------------------|
| Works offline (no internet) | Yes | Usually requires cloud |
| On-premise data storage | Yes | Often cloud-only |
| Real-time device monitoring | Yes | Usually periodic scans |
| Automated trust reports | Yes, with digital signatures | Basic logs at best |
| Tamper-proof audit trail | Yes, cryptographically chained | Plain log files |
| Screen freeze with bypass protection | Yes, with keyboard/mouse hooks | Basic window overlay |
| Policy auto-restore after exam | Yes, snapshot-based | Manual cleanup |
| Multiple concurrent exam sessions | Yes | Usually one at a time |
| Offline data buffering (encrypted) | Yes, AES-256-GCM | Data lost on disconnect |
| Open architecture | Customizable | Vendor locked |

---

## What We Can Additionally Offer

InfraProctor is built on a modular architecture. Based on your requirements, we can extend the platform with:

- **Custom policy rules** — block specific applications, websites, or registry changes tailored to your exam environment
- **Email/SMS alert notifications** — instant notifications to administrators when critical events occur, even if they're not watching the dashboard
- **Multi-center central dashboard** — a headquarters view aggregating data from all exam centers in real time
- **Candidate-machine mapping** — tie specific candidates to specific machines for per-candidate audit trails
- **Video recording integration** — CCTV camera feed integration alongside machine monitoring
- **Custom report templates** — branded PDF reports matching your organization's format requirements
- **API integration** — REST API for integration with your existing exam management or ERP systems
- **Linux agent support** — extend monitoring to Linux-based exam environments
- **Bandwidth-optimized mode** — compressed data transfer for centers with limited network capacity
- **Biometric integration** — fingerprint or face verification before allowing exam access

---

## Summary

InfraProctor gives you **complete control and visibility** over your exam infrastructure. Every USB device, every process, every clipboard action, every network connection — monitored, logged, and reported.

It runs on your network, stores data on your servers, and generates tamper-proof reports that can withstand scrutiny.

Whether you're managing 50 machines in a single lab or 500 across multiple centers — InfraProctor scales to fit your needs, without the complexity or cost of cloud-based alternatives.

---

**InfraProctor v3.1** | Built for high-stakes exam environments | Secure. Real-time. On-premise.
