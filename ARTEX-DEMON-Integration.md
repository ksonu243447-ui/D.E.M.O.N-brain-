# ARTEX × D.E.M.O.N Integration Plan

Prepared: 2026-12-29 | Status: source downloaded, NOT installed/run
Repo: https://github.com/juliourena/artex.git (fork of Autumn-27/ARTEX)
Local copy: workspace/goals/d-e-m-o-n-cyber-team/hidden_files/artex (~21 MB, commit f9642c1)

## ARTEX kya hai (README se, 2026-12-29)
- AI autonomous penetration testing system — Go backend + Next.js frontend, web dashboard localhost:8787
- PostgreSQL database zaroori; LLM key chahiye (Anthropic/OpenAI, UI se bhi configure hota hai)
- Features: task execution, exploration graph, findings, assets, traffic recording, human-in-the-loop approval/intercept, agent management, MCP support, ScopeSentry asset sync
- Docker image me common tools included (nmap, curl, ripgrep, npm)
- License: AGPL-3.0

## Is Muse machine par kyun nahi chal sakta (verified 2026-12-29)
- Docker/Podman nahi hai; Go bhi installed nahi (ARTEX ko Go 1.26.3 chahiye source build ke liye)
- RAM available sirf ~1.6 GiB — ARTEX + PostgreSQL + frontend build is machine ko slow/unstable kar sakta hai, Muse bhi yahi chalta hai
- Ye ek autonomous pentest tool hai: install/run karna matlab bahar ka code is machine par chalana — Sonu ke explicit go-ahead aur D.E.M.O.N scope approval ke bina nahi

## Sahi route: Sonu ka VPS (PentAGI wala hi plan)
1. Sonu VPS details de (IP/hostname, OS, RAM/CPU/disk, SSH user/port, Docker status) — password/key chat me kabhi nahi, Muse ki public SSH key VPS me add karo
2. VPS par Docker + ARTEX (docker compose) ya PentAGI — dono ek saath zaroori nahi, ek choose karna behtar hai (dono autonomous pentest systems hain, kaam overlap karta hai)
3. LLM API key secure entry se, admin password Sonu khud set karega
4. D.E.M.O.N connection: RAVEN scope approve kare → ARTEX sirf approved lab/own-app scope me task chalaye → findings SENTINEL/PATCH triage kare → fix → retest. Bina scope ke koi task nahi.

## ARTEX vs PentAGI (choose ek)
- ARTEX: halka (Go binary), human-in-the-loop approval/intercept strong, dashboard saaf, AGPL license
- PentAGI: zyada bada system, Docker sandbox isolation, API (Bearer token) ready
- Dono ke liye VPS + LLM key + authorized scope chahiye. Recommendation: pehle ek ko VPS par chalakar lab me test karo, dusra baad me agar zaroorat pade.

## Safety gate (D.E.M.O.N rules, hamesha)
- Sirf Sonu ki apni application / isolated lab / likhit permission wala scope
- Koi public target, kisi aur ka system, credential theft, phishing, DoS — kabhi nahi
- Har task se pehle scope, method, time window, stop condition confirm
- Findings unverified rahenge jab tak Blue Team triage + retest na ho
