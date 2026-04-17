# Stage 1 — Project Planning
 
**Status:** ✅ Complete
**Date:** April 2026
**Author:** [TgkCapture](https://github.com/TgkCapture)
**Document:** [`docs/Stage1_Planning.docx`](../docs/Stage1_Planning.docx)
 
---
 
## 1. Project Overview
 
**OpenAir** is an open-source, cross-platform mobile streaming application designed for any broadcaster — TV stations, radio networks, or streaming media organizations worldwide. It provides a unified digital platform enabling audiences to access broadcast content on their mobile devices, and can be self-hosted and customized by any media organization.
 
### Project Goals
 
- Live stream TV channels configured by the broadcaster
- Live stream radio channels configured by the broadcaster
- Access Video on Demand (VOD) content and archived programmes
- Listen to podcasts published by the broadcaster
- View advertisements, promotions, and programme schedules
- Access premium/paid content through a configurable freemium subscription model
---
 
## 2. Feasibility Study
 
| Dimension | Assessment | Notes |
|---|---|---|
| Technical | ✅ Feasible | HLS/RTMP streaming, Flutter + Go — proven stack |
| Financial | ⚠️ Requires Budget | CDN, hosting, developer costs must be allocated |
| Time | ✅ Feasible | MVP achievable in ~18 weeks |
| Operational | ✅ Feasible | Plugs into any broadcaster's existing content pipeline |
| Legal | ✅ Low Risk | Each broadcaster is responsible for their own content rights |
 
---
 
## 3. Technology Stack
 
| Layer | Technology | Reason |
|---|---|---|
| Mobile | Flutter | Single codebase for Android & iOS |
| Backend | Go (Golang) | High concurrency, ideal for streaming |
| Streaming | Nginx-RTMP + HLS | Industry standard for live streaming |
| Database | PostgreSQL | Reliable relational DB |
| Cache | Redis | Session & metadata caching |
| CDN | Cloudflare / AWS CloudFront | Fast delivery across Africa & beyond |
| Storage | AWS S3 / Backblaze B2 | VOD, podcasts, promos |
| Admin | React.js | Web-based content management dashboard |
| Auth | JWT + OAuth2 | Secure authentication |
| Payments | Stripe + Airtel Money / TNM Mpamba | International + local payments |
 
---
 
## 4. Risk Register
 
| Risk | Severity | Mitigation |
|---|---|---|
| Poor connectivity in target markets | High | Adaptive bitrate streaming + low-bandwidth mode |
| Content licensing issues | Medium | Each broadcaster responsible for their own rights |
| Scope creep | High | Locked MVP feature set; Agile sprints |
| Server overload at peak | High | Auto-scaling cloud infrastructure |
| Low user adoption | Medium | Simple UX, free tier, beta testing |
| Developer talent availability | Medium | Remote team; invest in local training |
| Payment gateway complexity | Medium | Local payments first; Stripe in Phase 2 |
 
---
 
## 5. Resource Plan
 
### Team
 
| Role | Count |
|---|---|
| Mobile Developer (Flutter) | 1–2 |
| Backend Developer (Go) | 1 |
| UI/UX Designer | 1 |
| Project Manager | 1 |
| QA Engineer | 1 |
| DevOps (Part-time) | 1 |
 
### Tools & Infrastructure
 
- **Version Control:** GitHub — [github.com/TgkCapture/openair](https://github.com/TgkCapture/openair)
- **Project Management:** GitHub Projects / Jira
- **Design:** Figma
- **Cloud:** AWS or DigitalOcean
- **Documentation:** GitHub Wiki + `.docx` per SDLC stage
---
 
## 6. Project Roadmap
 
| # | Phase | Duration | Deliverables |
|---|---|---|---|
| 1 | Planning | 2 weeks | Project Charter, Feasibility Report, Risk Register |
| 2 | Requirements Analysis | 2 weeks | Functional & Non-Functional Requirements, Use Cases |
| 3 | System Design | 3 weeks | Architecture Diagrams, DB Schema, Wireframes, API Spec |
| 4 | Implementation | 6 weeks | Mobile App, Backend API, Admin Dashboard |
| 5 | Testing & QA | 2 weeks | Test Reports, Bug Fixes, UAT Sign-off |
| 6 | Deployment | 1 week | App Store Release, Server Deployment |
| 7 | Maintenance | Ongoing | Bug fixes, updates, monitoring |
| | **Total** | **~18 weeks** | |
 
---
 
## 7. Business Model
 
### Freemium Tiers
 
| Tier | Description |
|---|---|
| Free | Live TV, Live Radio, Basic VODs — available to all users |
| Premium | Exclusive VODs, Special Programmes, Premium Podcasts — admin-gated |
 
### Payment Channels
 
- **Airtel Money** — primary local payment (Malawi & beyond)
- **TNM Mpamba** — secondary local payment
- **Stripe** — international card payments (Phase 2)
---
 
## 8. Deliverables Checklist
 
- [x] Project Goal & Scope Definition
- [x] Feasibility Study (5 dimensions)
- [x] Stakeholder Identification
- [x] Risk Register
- [x] Resource Plan
- [x] Technology Stack Decision
- [x] High-Level Project Roadmap
- [x] Business / Monetization Model
- [x] Documentation Strategy
---
 
**Next:** [Stage 2 — Requirements Analysis](Stage-2-Requirements)
 
---
*[← Back to Home](Home)*