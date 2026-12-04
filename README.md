# Siber Rota

A single-file study planner I built to keep myself consistent on four goals at once:

- **Typing:** 80 WPM at 95% accuracy
- **Cybersecurity:** from zero to junior SOC analyst, then the rest of the field (60-week roadmap that covers every item in the knowledge map)
- **English:** technical vocabulary and daily reading, listening, writing and speaking
- **GitHub:** one commit of English study notes every study day

The interface is in Turkish. No build step, no backend, no API keys.

**Live version:** https://efe-gucluturk.github.io/siber-rota/

## Why 3 hours a day?

The roadmap covers all 310 knowledge-map items, about 1,000 hours of focused work (my estimate; it varies by person). Everything a junior SOC role needs comes first and is done by week 32 (roughly 700 hours). Three hours on weekdays plus a light Saturday is about 17 hours a week, which finishes the 60-week roadmap in about 14 months. Four or more hours (about 11 months) tends to burn out within weeks; two hours is sustainable but stretches the plan to about 20 months. Sunday is a rest day on purpose.

| Block | Mon–Fri | Saturday |
|---|---|---|
| Typing | 20 min | 20 min |
| Cybersecurity | 95 min | ~45 min review |
| English | 40 min | 50 min |
| GitHub | 25 min | 25 min |

The daily length can be switched to 2 or 4 hours in the settings.

## Features

- **Today view:** the next cybersecurity lesson, today's English task, and a ready-made commit command. If you miss a day the plan does not break; you continue from the next lesson.
- **Typing test:** 30 s / 60 s / 2 min tests on English cybersecurity sentences, WPM and accuracy tracking, weak-key detection and a drill made only from your weakest letters.
- **"Did I learn it?" tests:**
  - 89 built-in multiple-choice questions mapped to the roadmap weeks, with spaced repetition for mistakes
  - Spaced repetition (Leitner) flashcards for about 120 technical and workplace English words
  - A weekly test
  - In the Claude version only: AI-generated questions for today's topic, and the Feynman technique, where you explain a topic in your own words and Claude scores it out of 10
- **Notes to GitHub in English:** write the day's note in Turkish or English. The Claude version translates it into a structured Markdown note (*What I learned / Key terms / Where I got stuck*). One click opens GitHub's "new file" page with the note pre-filled; you review it and press **Commit changes**.
- **Progress:** streak, total hours, projected finish date, WPM and accuracy charts, and a 16-week activity heatmap.
- **Ranks and badges:** XP from lessons, study hours, correct answers, map levels, typing tests, vocabulary and GitHub days moves you through 10 ranks (from "Green Hat rookie" to "Cyber Sage"). 36 badges for lessons, finished phases, streaks, hours, tests, typing speed, vocabulary, commits and the knowledge map, with progress bars for the ones still locked and a small celebration when a new one is earned.
- **Knowledge map (Harita):** 310 items to know, compiled from my cybersecurity reference catalogs: 24 competency domains (fundamentals to GRC, with ★ advanced topics such as protection rings, side-channel attacks, CAN bus/ADS-B and data poisoning), hacker "hat" colors, software tools, hardware devices (each with how to defend against it) and standards/frameworks (NIST CSF 2.0, CIS v8.1, OWASP, MITRE ATT&CK/D3FEND, CVSS v4, FIPS 203–205…). Each item has a 0–5 self-rating (don't know → recognize → can apply → can explain → can design → can research), a flashcard mode that shows your weakest items, and a review card on the Today view that brings back weak items from lessons you have already done. Every item is linked to the lesson that teaches it (for example "h05 · Wed").
- **Roadmap:** 7 phases, 60 weeks, 300 lessons:
  1. Foundations (weeks 1–10): hardware, number systems, Linux, networking, Python, Windows, databases and web basics, macOS and mobile OS
  2. Security core (11–20): concepts, ethics and law, cryptography and post-quantum, network security, OWASP and APIs, identity and Active Directory, GRC, Security+
  3. Blue team and SOC (21–32): logs, Splunk, Elastic/Wazuh/Sentinel, detection engineering (Sigma, YARA), PCAP, phishing, EDR, threat intel, hunting, SOAR, vulnerability management
  4. DFIR, malware and reverse engineering (33–40): incident response, disk and memory forensics, C, assembly, malware analysis, Ghidra
  5. Offensive view and red team (41–47): pentest methodology, OSINT and OpSec, exploitation concepts, AD attack surface and detection, purple teaming, CTF, bug bounty
  6. Cloud, DevSecOps and specialist areas (48–55): cloud, containers, Kubernetes, DevSecOps, threat modeling, supply chain, mobile/IoT/hardware, OT/ICS, wireless/RF/physical, AI security
  7. Proof and career (56–60): homelab, certification, CV, interviews, applications and a lifelong learning routine

  Each lesson lists the knowledge-map items it covers, so you can rate them right after the lesson.

## How to use it

There are two ways to open it:

| | Claude artifact version | GitHub Pages version |
|---|---|---|
| Where | Opened inside Claude (private to my account) | https://efe-gucluturk.github.io/siber-rota/ |
| Progress storage | Synced to my Claude account, so it is shared between phone and PC | `localStorage`, stays in that one browser only |
| AI question generation, scoring, note translation | Yes | No (built-in tests still work) |

Daily flow:

1. **Klavye:** take three 60-second tests, then do a weak-key drill.
2. **Bugün:** study the lesson, do the lab, then open the test with **"Öğrendim mi?"**.
3. **Test → Kelime:** review the due flashcards.
4. Write the day's note, translate it, and commit it to your notes repo.
5. Tick each block as you finish it.

To use the GitHub button, set your username, repo and branch in **Ayarlar** (settings). The repo must already have at least one commit, for example a README.

## Security and privacy

- **No secrets in the code.** There are no API keys, tokens or credentials, and no server.
- **No tracking or analytics.** The only external requests are Google Fonts and, when you click it, a link to `github.com`.
- **GitHub access without a token.** The app never sees your GitHub password or token. It opens `github.com/<user>/<repo>/new/<branch>?filename=…&value=…`, so the commit happens in your own logged-in GitHub session and only after you confirm it. The note text travels in that URL, so don't put anything private in a note you plan to commit.
- **Untrusted text is never rendered as markup.** User input and AI responses are escaped or set with `textContent`.
- In the Claude version, progress is stored under a per-user private path that only the signed-in owner can read.

## Tech

Plain HTML, CSS and JavaScript in one file (`index.html`), with no dependencies besides the IBM Plex fonts. Charts are hand-drawn SVG. Light and dark themes follow the system setting.

## License

MIT

---

### Türkçe özet

Klavye hızı (80 WPM / %95), sıfırdan junior SOC analistliği, İngilizce ve düzenli GitHub kullanımı için hazırladığım günlük çalışma planı. Günde 3 saatlik bir plan sunuyor, ne öğrendiğini testlerle ölçüyor ve ilerlemeyi takip ediyor. Notlarını İngilizce olarak GitHub'a eklemeni de kolaylaştırıyor. Kodda API anahtarı yok, sunucu yok. GitHub Pages sürümünde veriler sadece kullandığın tarayıcıda kalır.
