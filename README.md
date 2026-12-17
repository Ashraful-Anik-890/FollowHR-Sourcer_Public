<div align="center">

<img src="resources/banner1.jpeg" alt="FollowHR Sourcer — One-click LinkedIn sourcing, powered by Follow AI" width="100%"/>

# FollowHR Sourcer

**One-click LinkedIn sourcing. Work of 10 recruiters at once.**

A Chrome extension that parses LinkedIn profiles, scores candidate quality, lets you fix data with AI, and pushes verified records straight into **Follow HR**.

![Chrome MV3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?logo=postgresql&logoColor=white)
![Claude](https://img.shields.io/badge/AI-Anthropic%20Claude-D97757)

</div>

---

## Why

Manually copying candidates from LinkedIn into an ATS is slow, error-prone and inconsistent. FollowHR Sourcer collapses it into one workflow: **open a profile → review → push**.

## ✨ Features

<img src="resources/banner2.jpeg" alt="Feature overview" width="100%"/>

- ⚡ **1-Click Push** — send a LinkedIn profile to Follow HR as a *Candidate* or a *Contact*.
- 🧠 **Follow AI assistant** — correct or enrich parsed data in plain English ("add Node.js to skills").
- 📊 **Profile quality score** — instant 0–100 score that tells you exactly what is missing.
- 🔍 **Parse log & data view** — see what parsed, what failed, and inspect every field before pushing.
- 📤 **JSON export** — download clean structured profile data.
- 🩹 **Self-healing extraction** — when LinkedIn changes its data format, AI repairs the parser.
- 🛡️ **Account-safe** — runs in the recruiter's own session with built-in rate limiting and a push queue.
- 💾 **Per-profile memory** — notes, contact details and chat history are saved for each profile.
- 🚦 **Live status badge** — the toolbar icon shows when a profile is loading, ready, or failed.

## 🖥️ In action

<img src="resources/banner3.jpeg" alt="Parsed data shown beside a live LinkedIn profile" width="100%"/>

<p align="center">
  <img src="resources/Dashboard.png" alt="Popup dashboard" height="460"/>
  &nbsp;&nbsp;
  <img src="resources/AI Chats.png" alt="Follow AI assistant" height="460"/>
</p>

## 🧭 Architecture at a glance

```
 LinkedIn tab ──► Chrome extension (MV3) ──► FastAPI backend ──► Follow HR ATS
                  │ detects profile          │ parses + merges      
                  │ reads data using the     │ scores quality       
                  │ recruiter's own session  │ AI heal / AI correct 
                  │ rate limiter + queue     │ PostgreSQL audit log 
                  └ popup UI                 └ Anthropic Claude
```

| Layer | Role | Tech |
|:--|:--|:--|
| **Extension** | Detects the open profile, fetches its structured data, drives the popup UI | Chrome MV3, vanilla JS |
| **Backend** | Parses and merges data, scores it, calls AI, proxies pushes to the ATS | FastAPI, Pydantic, SQLModel |
| **Database** | Audit log of every parse, versioned extraction strategies, push staging | PostgreSQL |
| **AI** | Field correction, parser self-healing | Anthropic Claude |
| **Follow HR** | Destination ATS for candidates and contacts | Follow HR API |

**Design principles:** no page scraping (structured data only), deterministic scoring (no AI latency), every failure logged and surfaced, AI edits never overwrite good data.

## 🔄 Recruiter workflow

1. Open any LinkedIn profile — the extension badge turns green.
2. Click the icon, choose **Add Candidate** or **Add Contact**, pick a department.
3. Review the quality score and parse log; fix anything with **Follow AI**.
4. **Push to Follow HR** — or export JSON.

## 📁 Repository contents

This repository is the public showcase for the project. The source code lives in a private repository.

```
resources/    banners and screenshots used above
README.md     this overview
```
