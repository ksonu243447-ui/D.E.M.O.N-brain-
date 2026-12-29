# PentAGI × D.E.M.O.N — Integration Plan

Owner: Sonu
Requested: 2026-12-29
Source: https://github.com/vxcontrol/pentagi.git
Mode: PASSIVE / LAB ONLY — no active testing until Sonu confirms application, environment, and authorized scope.

## Current status (checked 2026-12-29)

- Source code downloaded to the D.E.M.O.N workspace (`hidden_files/pentagi`, about 155 MB).
- PentAGI is **not installed and not running**. Nothing from the repository has been built or executed.
- The downloaded content failed an execution-risk check, so installing/building/running it needs Sonu's explicit go-ahead first, knowing that processing it can run code.
- This Muse machine has **no Docker and no Podman**, which PentAGI requires (Docker + Docker Compose, or Podman).
- Machine check: 4 CPUs and about 149 GB free disk are enough, but only about 1.0 GB RAM was available at check time (7.8 GB total, mostly in use). PentAGI's stated minimum is 2 vCPU, 4 GB RAM, and 20 GB free disk — so running it here would likely be unstable even if Docker existed.
- PentAGI also needs at least one LLM provider account/key (for example OpenAI, Anthropic, Gemini, or a local Ollama setup). Keys must go through secure entry, never pasted in chat or the dashboard.
- No target, scope, or test window has been confirmed yet, so even a running PentAGI must not touch any system.

## What PentAGI is (from its own README)

A self-hosted, multi-agent system for autonomous penetration testing: you describe a target and goal, its agents plan and run professional security tools inside an isolated Docker sandbox, store results in PostgreSQL, and produce reports. It offers a web UI plus REST and GraphQL APIs with Bearer-token authentication, which is how D.E.M.O.N would connect to it once an instance is running.

## How D.E.M.O.N will use it (role mapping)

- **RAVEN** (Red Commander): approves each exercise plan, scope, window, and stop conditions before any PentAGI flow is created. Cannot expand scope.
- **GHOST / VIPER / ZERO**: prepare the lab test brief (hypothesis, exact authorized assets, permitted methods, rate limits). PentAGI runs only that approved brief, only against the lab/authorized target.
- **NYX**: tabletop/awareness scenarios only; PentAGI is never used for deceptive messages or credential collection.
- **SENTINEL / AEGIS / PATCH / FORENSIC / LOCK** (Blue Team): read PentAGI reports as *unverified* findings, triage, prioritize fixes, and require a passed retest before anything is marked fixed.
- **ORACLE**: audit trail — who approved what, when it ran, evidence links, cleanup confirmation, control mapping.

Connection flow once an instance exists:
Sonu approval → D.E.M.O.N scope gate → PentAGI API (Bearer token, stored securely) → isolated lab target → report back to D.E.M.O.N dashboard → Blue Team triage → fix → retest.

## Safety boundaries (unchanged)

- Authorized lab / Sonu's own application / written-permission scope only. Sonu saying a target is his does not make a third-party target authorized.
- No ransomware, destructive malware, credential theft, real phishing, MFA bypass, persistence, evasion, data exfiltration, or denial-of-service.
- Safe proof-of-concept only: minimal impact, test data, no sensitive-data access, immediate cleanup.
- Stop immediately on instability, unexpected access, sensitive-data exposure, or scope uncertainty; notify Sonu.
- Never paste passwords, API keys, private keys, cookies, or recovery codes into chat or the dashboard.
- If PentAGI is ever exposed beyond localhost, change its default admin password immediately and put it behind HTTPS with restricted access. Best practice from its own docs is a separate worker node so agent execution is isolated from the main system.

## Options to actually run it

1. **Separate VPS or Sonu's own PC with Docker (recommended):** a small Linux server/PC with Docker, at least 4 GB RAM (more is better), and an LLM provider key. D.E.M.O.N then connects to it through its API token. This keeps autonomous tool execution off the Muse machine.
2. **Try on this Muse machine anyway:** would first need Sonu's go-ahead after the execution-risk warning, plus a Docker/Podman route that may not be available in this VM, and RAM is currently tight. High chance of failure or slowness.
3. **Plan only for now:** keep this integration design, finish the D.E.M.O.N scope details (application, environment, stack), and install PentAGI when a proper host is ready.

## Still needed from Sonu

- Go-ahead decision on processing/running the downloaded code, and which host option above.
- LLM provider choice (key via secure entry only).
- Application name, location (link/repo/code), environment (lab/staging/approved production), stack.
- Exact authorized assets, out-of-scope assets, permitted methods, test window, rate limits, emergency contact, stop conditions.

## Update — 2026-12-29 00:58 IST

- Sonu completed GitHub login and said to install PentAGI now.
- GitHub access verified: account `ksonu243447-ui` is connected and 13 repositories are visible to Muse, including private ones and `D.E.M.O.N-brain-`. Repository access is therefore working; this does not by itself install PentAGI.
- This Muse machine was rechecked: still no Docker/Podman, and only about 589 MiB RAM was available (7.8 GB total, mostly in use by Muse itself), below PentAGI's 4 GB minimum. Installing Docker + the full PentAGI stack here would very likely destabilize Muse and still could not run agents without an LLM provider key.
- Decision still needed: which host (VPS / Sonu's PC / find a cheap VPS), and which LLM provider key Sonu will provide through secure entry.
