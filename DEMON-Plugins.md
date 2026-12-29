# D.E.M.O.N Core — Plugin Registry

D.E.M.O.N core (11-member team + dashboard + schedules) ke saath bahar ke tools plugins ki tarah judte hain.
Har plugin ka status yahan sach-sach likha jayega: REGISTERED (plan ready), INSTALLED (host par laga), CONNECTED (test karke verified), ACTIVE (scope-approved task chal raha hai).
Bina test kiye koi plugin CONNECTED nahi kahlayega. Har plugin D.E.M.O.N authorization gate ke neeche chalega — scope approve hue bina koi task nahi.

---

## Core Brain — D.E.M.O.N-brain- (Sonu ka apna repo)
- **Repo:** ksonu243447-ui/D.E.M.O.N-brain- (GitHub connected, access verified 2026-12-29)
- **Role:** D.E.M.O.N core ki memory/knowledge — team rules, scope, findings, lessons yahan sync honge (Sonu ka faisla 2026-12-29: core brain ki tarah use hoga, testing scope nahi)
- **Status:** REGISTERED as Core Brain. Repo abhi lagbhag khaali hai (sirf AI Studio README, verified 2026-12-29) — brain content D.E.M.O.N files se sync hoga, har push Sonu ke approval se.
- **Owner in team:** ORACLE (memory/GRC) + SENTINEL

## Plugin 01 — ARTEX (Red Team engine)
- **Repo:** https://github.com/juliourena/artex.git (fork of Autumn-27/ARTEX)
- **Type:** AI autonomous penetration testing system (Go + Next.js dashboard, PostgreSQL, LLM key)
- **License:** AGPL-3.0
- **Status:** REGISTERED — source D.E.M.O.N workspace me hai (hidden_files/artex, ~21 MB), install Sonu ke VPS par hoga, VPS details pending
- **Owner in team:** RAVEN (scope/rules) → VIPER/GHOST (task) → SENTINEL/PATCH (findings triage/retest)
- **Connect kaise hoga:** VPS par Docker Compose se ARTEX (port 8787) → admin password Sonu set karega → LLM key secure entry se → D.E.M.O.N dashboard me plugin card status dikhayega
- **Gate:** Sirf approved lab / Sonu ki apni app / likhit scope. Human-approval intercept hamesha ON.
- **Plan file:** ARTEX-DEMON-Integration.md

## Plugin 02 — PentAGI (Red Team engine, alternate)
- **Repo:** https://github.com/vxcontrol/pentagi.git
- **Type:** Self-hosted multi-agent autonomous pentest system (Docker sandbox, PostgreSQL/pgvector, Bearer-token API)
- **Status:** REGISTERED — source workspace me hai (hidden_files/pentagi, ~155 MB), install VPS par hoga
- **Note:** ARTEX aur PentAGI dono ek kaam ke hain — pehle ek ACTIVE hoga, dusra standby rahega. Sonu ne ARTEX ko VPS par lagane ka faisla kiya hai (2026-12-29).
- **Plan file:** PentAGI-DEMON-Integration.md

---

## Naya plugin jodne ka tareeka
1. Repo ka naam/link Sonu dega
2. ORACLE pehle read-only evaluation karega: license, maintenance, requirements, security, data access
3. Plugin yahan REGISTERED hoga, plan file banegi
4. Install sirf sahi host (VPS/lab) par, Sonu ke go-ahead se
5. Connection test ke baad hi CONNECTED; scope approval ke baad hi ACTIVE
6. Findings hamesha Blue Team triage + retest se guzrenge
