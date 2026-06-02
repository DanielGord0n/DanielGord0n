# Daniel Gordon

**Software Engineer | Cloud, DevOps and AI Systems | Co-founder of TellTours**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-daniel--gordon2-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/daniel-gordon2)
[![Portfolio](https://img.shields.io/badge/Portfolio-danielgordon.vercel.app-000000?style=flat&logo=vercel)](https://danielgordon.vercel.app)
[![TellTours](https://img.shields.io/badge/TellTours-telltours.com-1DB954?style=flat&logo=googlemaps)](https://telltours.com)
[![Email](https://img.shields.io/badge/Email-gordondan2@gmail.com-EA4335?style=flat&logo=gmail)](mailto:gordondan2@gmail.com)

---

I build and operate production systems at the intersection of cloud infrastructure, AI pipelines, and real-world deployment. Currently finishing my B.Sc. Honours Computer Science and Management at Wilfrid Laurier University while working as a Cloud and DevOps intern at WellnessLiving and building TellTours on the side.

I am drawn to roles where I own systems end-to-end, ship fast in ambiguous environments, and work directly at the intersection of engineering and real-world client impact. Targeting **Forward Deployed Engineer** and field engineering roles in the AI and cloud infrastructure space.

---

## What I Am Building

### TellTours - AI Tour Guide App
> Co-founder and lead engineer. Pre-release, beta waitlist live at [telltours.com](https://telltours.com)

A production mobile app that generates real-time, context-aware AI narration as users walk, drive, or ride through any city. Supports Apple CarPlay, Android Auto, and multilingual narration.

**Architecture highlights:**
- Provider-agnostic AI narration pipeline routing between Gemini (primary), OpenAI (fallback), and Ollama (local dev) via a unified client interface, hot-swappable with no code changes
- AI system prompts externalized into Firestore with in-memory caching, TTL, and hardcoded fallbacks for zero-redeploy behavior tuning in production
- Keyless CI/CD via GitHub Actions and Workload Identity Federation, eliminating static service account keys entirely across dev and prod environments
- In-flight LLM observability logging (model, token count, latency in ms) on every narration call
- Real-time geofenced playback triggers in React Native with a full GPS simulator for local testing

**Stack:** React Native, Expo, Node.js, Express, GCP (Cloud Run, Firestore, Cloud TTS), Gemini, OpenAI, GitHub Actions

---

## What I Do at Work

### WellnessLiving Systems - Cloud and DevOps Intern
> Apr 2026 - Present

Operating and automating cloud infrastructure across a 17-account AWS organization.

- Reduced S3 storage costs across 455 buckets ($8,214/mo) by auditing via Python and applying Intelligent-Tiering lifecycle policies, confirming 151,892 object transitions within 4 days
- Hardened 79 WordPress EC2 instances fleet-wide via SSM Run Command with zero direct server access, deploying a 7-step security standard and producing a 33-flag prioritized remediation report
- Executed a PHP 8.3 upgrade across 78 live client sites via staged batches (10/25/42), catching a critical missing extension before full-fleet impact
- Discovered that CloudWatch S3 metrics silently returned empty data on 14 buckets due to disabled server-access logging and built a three-layer verification framework that prevented 4 active production buckets from being incorrectly modified
- Authored a 14-section production SOP for OS patch management across Amazon Linux 2023, Ubuntu 22.04, and Windows Server 2025, reviewed and approved by senior engineers

---

## Tech Stack

**Cloud**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white)

**Backend and AI**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=google&logoColor=white)

**DevOps**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![SSM](https://img.shields.io/badge/AWS_SSM-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)

---

## Other Projects

### AI WhatsApp Summarization Platform
Production system processing high-volume conversational data and delivering automated daily summaries to 200+ subscribers. Built backend APIs, data ingestion pipeline, and output validation layer. Reduced latency 30% through batching, caching, and request orchestration.

### Combinatorial Mathematics HPC Solver
High-performance C++ simulated annealing solver deployed across 4 national supercomputing clusters (Trillium, Nibi, Fir, Rorqual) via SLURM, coordinating 10,000+ CPU cores. Actively searching for BS(45), which would constitute a new world record in combinatorial mathematics.

---

## Certifications

- AWS Certified Cloud Practitioner (May 2026)
- AWS Solutions Architect Associate (In progress)
- SHARCNET HPC / SLURM Course, Digital Research Alliance of Canada (Mar 2026)
- Claude Code 101 + Claude 101, Anthropic (May 2026)

---

## Currently

- Finishing B.Sc. Honours CS and Management at Wilfrid Laurier (Dec 2026)
- Building TellTours toward public launch
- Studying for AWS Solutions Architect Associate
- Open to Forward Deployed Engineer, Cloud, and DevOps roles in Toronto and the Bay Area

---

*If you are a recruiter or engineer and want to talk, reach me at gordondan2@gmail.com or on [LinkedIn](https://linkedin.com/in/daniel-gordon2).*
