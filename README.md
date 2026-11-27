# Julian Andres Rodriguez Garcia

**Systems Engineer · Python Backend · Linux · Security · Aeis LLC**

I build software for sensitive data and my own products, and I document how I build it.
I care about work that leaves reviewable evidence: running code, tests, documentation,
and labs anyone can reproduce.

---

## Current work

**Software Engineer — SAM, healthcare billing audit for a public hospital**

I design and build SAM end to end: a local, *fail-closed* system that audits hospital
invoices against Colombian regulations before they are filed, then manages payer objections
(glosas) and collections.

- A modular Python 3.12 architecture: a shared core, one module per business process and a
  local API that ties them together, installed per user on Windows.
- Strict typing, exact money handling and tests written before the code, with CI on Linux
  and Windows and signed commits for every change.
- Built for sensitive health data: hostile files are rejected, every read and write stays
  inside approved folders, and errors never expose patient data.
- Deterministic, reproducible results: atomic writes, byte-for-byte identical reports and
  reference data verified against signed SHA-256 manifests.

**[Aeis LLC](https://aeisone.com)**

- **Aeis v** — free vocal chain generator for FL Studio producers: every press builds a new,
  original chain for the chosen genre from stock plugins, driven by a from-scratch engine and
  a YAML preset library. A companion desktop app for Mac and Ableton support are in progress.
- **[The Farm App](https://farm.aeisone.com)** — a farming game on Solana where cows are
  NFTs that breed, eat and trade between players. Phantom wallet sign-in, payments
  verified on the server, and Supabase functions that take the player's identity from
  the session, never from the client. Live on Solana mainnet.
- **The Beauty App** — iOS marketplace for independent beauty professionals: bookings,
  Mapbox search, Firestore data, and geolocation with Capacitor.
  https://apps.apple.com/us/app/the-beauty-app/id6789223034

---

## Projects

- **umbral** *(in development, with a partner)* — a desktop firewall for AI that warns
  about, hides or blocks sensitive data before it reaches an AI service. I build the
  gateway in Go on RHEL, using the Red Hat stack: Podman and Buildah, UBI images, Quadlet,
  SELinux policy and Ansible.
- **[AGI](https://github.com/JulianRodriguezETH/agi)** — a Windows desktop app that counts
  cattle in drone video without counting the same animal twice: a fine-tuned YOLOX detector on
  ONNX Runtime, frames stitched onto one ground plane with OpenCV, human review of every count,
  and Ed25519-signed PDF reports from an encrypted local database. MIT licensed.
- **homelab** — learning Red Hat the way it runs in production, on hardware I already own:
  a RHEL 10 VM (SELinux enforcing, firewalld, key-only SSH, persistent journal, kernel
  management with `grubby`, snapshots before every experiment) and an always-on Debian
  server running Pi-hole and Uptime Kuma. Next: Ansible playbooks to rebuild the server
  from scratch, and a Fedora VM to security-test my own projects.

<!-- Each new project: what it does, how it does it, and what made it hard or interesting. -->

---

## Toolkit

**Backend**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![uv](https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![mypy](https://img.shields.io/badge/mypy_strict-2A6DB2?style=for-the-badge)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Qt](https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**Mobile & web**

![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)
![Firebase](https://img.shields.io/badge/Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Mapbox](https://img.shields.io/badge/Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)

**Operations**

![Red Hat Enterprise Linux](https://img.shields.io/badge/RHEL-EE0000?style=for-the-badge&logo=redhat&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=for-the-badge&logo=pihole&logoColor=white)

**Security**

![SELinux](https://img.shields.io/badge/SELinux-555555?style=for-the-badge)
![firewalld](https://img.shields.io/badge/firewalld-555555?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![pip-audit](https://img.shields.io/badge/pip--audit-555555?style=for-the-badge)
![gitleaks](https://img.shields.io/badge/gitleaks-555555?style=for-the-badge)
![SSH](https://img.shields.io/badge/SSH-555555?style=for-the-badge)
![Signed commits](https://img.shields.io/badge/Signed_commits-555555?style=for-the-badge)

---

## Education & certifications

- Systems Engineering, Universidad Autonoma de Bucaramanga - final year, expected Dec. 2026
- Preparing: **RHCSA (EX200)**, Red Hat Certified System Administrator, then RHCE
  <!-- each certification with issue date and validity, e.g.:
     CompTIA Security+ (SY0-701) — issued Mon YYYY, valid through Mon YYYY -->

---

## Writing & talks

Upcoming
<!-- Talks, labs or notes already confirmed or in progress, with date. -->

<!-- Move each item here once it happens, newest first, with date and link. -->

---

## Find me online

[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/julian9eth)
