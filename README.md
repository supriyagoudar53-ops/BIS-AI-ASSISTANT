<div align="center">

<img src="./docs/assets/hero_motion.svg" width="100%" alt="BIS AI ASSISTANT Header" />

<br/><br/>

# BIS AI ASSISTANT
### AI-Powered Intelligent Assistant for Indian Standards & Certification

*Integrated with the Official BIS Portal — [manakonline.in](https://www.manakonline.in)*

<br/>

`Next.js 16 (App Router)` &nbsp;•&nbsp;
`React 19` &nbsp;•&nbsp;
`Google Gemini Flash (Vision + Text)` &nbsp;•&nbsp;
`Supabase pgvector RAG` &nbsp;•&nbsp;
`GIGW 3.0 & IS 17802:2021`

</div>

---

## Overview

**BIS AI ASSISTANT** is an AI-powered regulatory and consumer assistance portal designed around the **Bureau of Indian Standards (BIS)** ecosystem and integrated with **[manakonline.in](https://www.manakonline.in)** for statutory licensing and official workflows.

India's standards framework spans over 20,000 Indian Standards (IS codes) and hundreds of mandatory Quality Control Orders (QCOs). BIS AI ASSISTANT bridges the information gap for both everyday consumers and MSME manufacturers through two dedicated workflows:

1. **For Citizens & Consumers**: Instant multimodal verification of product labels and ISI marks using Gemini Vision, deterministic license validation (ISI CM/L, CRS, HUID), voice-enabled guidance across 22 Scheduled Indian languages, and consumer grievance filing.
2. **For MSME Manufacturers**: End-to-end certification pathway guidance (Scheme I, Scheme II, FMCS), automated mandatory document checklists, and clause-grounded regulatory Q&A over Indian Standards—with direct routing to **[manakonline.in](https://www.manakonline.in)** for official applications.

---

## Official Portal Integration (`manakonline.in`)

While **BIS AI ASSISTANT** provides AI-driven regulatory guidance, mark verification, and document preparation, all statutory license applications, renewals, and official BIS filings are linked directly to the Bureau of Indian Standards' official portal:

- **Official BIS Online Portal**: [https://www.manakonline.in](https://www.manakonline.in)
- **BIS Main Website**: [https://www.bis.gov.in](https://www.bis.gov.in)

---

## Key Features

| Feature | Description |
| :--- | :--- |
| **AI Regulatory Copilot (`/chat`)** | Clause-grounded Q&A over Indian Standards (IS codes) powered by Gemini Flash and Supabase `pgvector` RAG, supporting English, Hindi, and Hinglish. |
| **Multimodal Mark & License Checker (`/checker`)** | Camera and image forensics for packaging labels alongside deterministic regex validation for **ISI (`CM/L-XXXXXXX`)**, **CRS (`R-XXXXXXXX`)**, and **Gold Hallmarking (`HUID`)**. |
| **Certification Pathways Matrix (`/pathway`)** | Interactive comparison of Scheme I (ISI Mark), Scheme II (Compulsory Registration Scheme), and FMCS certification processes, timelines, and fees. |
| **Grievance & Complaint Portal (`/complaint`)** | Guided consumer complaint submission with reference ID generation and real-time status tracking. |
| **BIS Regional Office Finder (`/offices`)** | Searchable directory of regional and branch BIS offices across India. |
| **Standards Library (`/standards`)** | Browsable catalog of key Indian Standards and Quality Control Orders (QCOs). |
| **GovTech Accessibility** | Built with GIGW 3.0 and IS 17802:2021 (WCAG 2.1 Level AA) accessibility guidelines and Web Speech API support. |

---

## Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI
- **AI & Retrieval**: Google Gemini Flash (Multimodal Vision & Text), Supabase (`pgvector` RAG)
- **Voice & Accessibility**: Web Speech API (22 Scheduled Indic Languages), ARIA 1.2, Skip Links
- **Deployment**: Vercel / Node.js 18+

---

## Project Structure

```text
BIS-AI-ASSISTANT/
├── app/                            # Next.js App Router pages & API routes
│   ├── page.tsx                    # Dual-persona landing portal
│   ├── chat/                       # AI Regulatory Copilot interface
│   ├── checker/                    # ISI / CRS / HUID mark & license checker
│   ├── pathway/                    # Certification pathways & document checklist
│   ├── complaint/                  # Consumer grievance filing & tracking
│   ├── offices/                    # Regional BIS office directory
│   ├── standards/                  # Indian Standards (IS code) browser
│   ├── about/                      # Portal overview & attribution
│   └── api/                        # Serverless backend endpoints
│       ├── chat/route.ts           # Gemini RAG chat endpoint
│       ├── mark-check/route.ts     # Vision-based mark analysis
│       ├── license-check/route.ts  # Deterministic license validator
│       └── complaints/route.ts     # Grievance submission & lookup
├── components/                     # Shared UI & GIGW-compliant components
├── data/                           # Static standards, mock licenses, and office data
├── lib/                            # Gemini client, Supabase client, and fallbacks
├── scripts/                        # Database seeding and vector embedding scripts
├── supabase/migrations/            # PostgreSQL + pgvector schema
└── public/                         # Logos, emblems, and static assets


## Local Setup & Installation

### 1. Prerequisites
- **Node.js 18+** installed
- A free **[Supabase](https://supabase.com)** account with `pgvector` enabled
- A **[Google AI Studio](https://aistudio.google.com)** account (`GEMINI_API_KEY`)

### 2. Clone & Install Dependencies
```bash
git clone [https://github.com/supriyagoudar53-ops/BIS-AI-ASSISTANT.git](https://github.com/supriyagoudar53-ops/BIS-AI-ASSISTANT.git)

cd BIS-AI-ASSISTANT
npm install


###   Credits & Attribution
Customized & Maintained By: Supriya Shivanagouda Goudar — Enhanced BIS AI ASSISTANT with direct manakonline.in official portal integration.
Original Creator & Base Architecture: Originally created by Ishan Gupta (LinkedIn) and Team Strophoid (BIS-AI-Saathi), released under the MIT License.