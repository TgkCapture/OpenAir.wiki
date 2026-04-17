# 📡 OpenAir — Open Source Broadcaster Streaming Platform
 
> **OpenAir** is a free, open-source, cross-platform mobile streaming application that any TV station, radio network, or media organization can deploy, self-host, and customize.
 
**Repository:** [github.com/TgkCapture/openair](https://github.com/TgkCapture/openair)
**Maintained by:** [TgkCapture](https://github.com/TgkCapture)
**License:** MIT
**Status:** 🚧 In Active Development
 
---
 
## 🌍 What is OpenAir?
 
OpenAir lets any broadcaster offer their audience a modern mobile experience — live TV, live radio, VOD, podcasts, and more — through a single configurable app available on both Android and iOS.
 
**Key highlights:**
- 📺 Live TV & Radio streaming (HLS/RTMP)
- 🎬 Video on Demand (VOD) & Podcasts
- 💰 Freemium model — admins control what is free vs. paid
- 🛠️ Self-hosted & fully configurable per broadcaster
- 🌐 Cross-platform — Android & iOS from a single Flutter codebase
- ⚙️ Admin dashboard for content & subscription management
---
 
## 🏗️ Tech Stack
 
| Layer | Technology |
|---|---|
| Mobile App | Flutter (Dart) |
| Backend / API | Go (Golang) |
| Streaming | Nginx-RTMP + HLS |
| Database | PostgreSQL |
| Cache | Redis |
| CDN | Cloudflare / AWS CloudFront |
| Media Storage | AWS S3 / Backblaze B2 |
| Admin Dashboard | React.js |
| Auth | JWT + OAuth2 |
| Payments | Airtel Money · TNM Mpamba · Stripe |
 
---
 
## 📖 SDLC Documentation
 
This Wiki documents the full Software Development Life Cycle for OpenAir. Each stage has its own page and a corresponding downloadable `.docx` deliverable.
 
| Stage | Title | Status | Wiki Page |
|---|---|---|---|
| 1 | Planning | ✅ Complete | [Stage 1 — Planning](Stage-1-Planning) |
| 2 | Requirements Analysis | 🚧 In Progress | [Stage 2 — Requirements](Stage-2-Requirements) |
| 3 | System Design | ⏳ Pending | Stage 3 — System Design |
| 4 | Implementation | ⏳ Pending | Stage 4 — Implementation |
| 5 | Testing & QA | ⏳ Pending | Stage 5 — Testing |
| 6 | Deployment | ⏳ Pending | Stage 6 — Deployment |
| 7 | Maintenance | ⏳ Pending | Stage 7 — Maintenance |
 
---
 
## 📂 Repository Structure
 
```
openair/
├── mobile/          # Flutter mobile app (Android + iOS)
├── backend/         # Go API server
├── streaming/       # Nginx-RTMP + HLS config
├── admin/           # React.js admin dashboard
├── docs/            # Formal SDLC documents (.docx)
│   ├── Stage1_Planning.docx
│   ├── Stage2_Requirements.docx
│   └── ...
├── docker/          # Docker & deployment configs
└── README.md
```
 
---
 
## 🚀 Getting Started (Coming Soon)
 
Setup and deployment guides will be added as development progresses.
 
---
 
## 🤝 Contributing
 
OpenAir is open to contributions. Please read the `CONTRIBUTING.md` file before submitting pull requests.
 
---
 
*OpenAir Wiki — maintained by [TgkCapture](https://github.com/TgkCapture)*