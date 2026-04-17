# Stage 2 — Requirements Analysis
 
**Status:** ✅ Complete
**Date:** April 2026
**Author:** [TgkCapture](https://github.com/TgkCapture)
**Document:** [`docs/OpenAir_Stage2_Requirements.docx`](..tree/main//docs/OpenAir_Stage2_Requirements.docx)
---
 
## 1. Introduction
 
This document defines the complete requirements for OpenAir. It covers all functional requirements, non-functional requirements, user roles, use cases, and constraints that guide the system design and development phases.
 
---
 
## 2. User Roles
 
| Role | Who They Are | Key Capabilities |
|---|---|---|
| Guest | Unauthenticated visitor | Browse catalogue, view free previews, register/login |
| Free User | Registered, no subscription | Watch free streams, free VODs, free podcasts |
| Premium User | Registered + active subscription | All free content + premium VODs, podcasts, programmes |
| Content Manager | Broadcaster staff / admin | Upload content, manage streams, toggle free/paid |
| Super Admin | Platform owner (broadcaster IT) | Full system access — users, streams, billing, analytics |
 
---
 
## 3. Functional Requirements
 
### 3.1 Authentication & User Management
 
| ID | Feature | Priority |
|---|---|---|
| FR-01 | User Registration (email or social login) | Must Have |
| FR-02 | User Login | Must Have |
| FR-03 | Password Reset via OTP | Must Have |
| FR-04 | Profile Management | Should Have |
| FR-05 | JWT Session Management (24hr access / 30d refresh) | Must Have |
| FR-06 | Account Deletion | Should Have |
 
### 3.2 Live Streaming — TV & Radio
 
| ID | Feature | Priority |
|---|---|---|
| FR-07 | Live TV Playback | Must Have |
| FR-08 | Live Radio Playback | Must Have |
| FR-09 | Channel Listing with logo and status | Must Have |
| FR-10 | Background Audio for radio | Must Have |
| FR-11 | Adaptive Bitrate Streaming (ABR) | Must Have |
| FR-12 | Low Bandwidth Mode | Must Have |
| FR-13 | Stream Lock for premium channels | Must Have |
| FR-14 | Now Playing Info | Should Have |
 
### 3.3 Video on Demand (VOD)
 
| ID | Feature | Priority |
|---|---|---|
| FR-15 | VOD Catalogue with thumbnails and categories | Must Have |
| FR-16 | VOD Playback with standard controls | Must Have |
| FR-17 | VOD Search | Must Have |
| FR-18 | VOD Categories (news, sports, drama, etc.) | Must Have |
| FR-19 | Continue Watching (resume playback) | Should Have |
| FR-20 | Related Content Suggestions | Nice to Have |
| FR-21 | VOD Access Control (free/premium toggle) | Must Have |
| FR-22 | Offline Download for premium users | Nice to Have |
 
### 3.4 Podcasts
 
| ID | Feature | Priority |
|---|---|---|
| FR-23 | Podcast Listing | Must Have |
| FR-24 | Episode Playback with speed control | Must Have |
| FR-25 | Background Playback | Must Have |
| FR-26 | Subscribe to Podcast | Should Have |
| FR-27 | Episode Queue | Should Have |
| FR-28 | Podcast Access Control | Must Have |
 
### 3.5 Programme Schedule
 
| ID | Feature | Priority |
|---|---|---|
| FR-29 | Programme Guide (daily/weekly) | Must Have |
| FR-30 | Programme Reminders | Should Have |
| FR-31 | Now & Next on Home Screen | Must Have |
 
### 3.6 Ads & Promotions
 
| ID | Feature | Priority |
|---|---|---|
| FR-32 | Pre-roll Ads for free users | Must Have |
| FR-33 | Banner Promotions from admin | Should Have |
| FR-34 | Ad-Free Premium experience | Must Have |
| FR-35 | Promo Cards on Home Screen | Should Have |
 
### 3.7 Subscription & Payments
 
| ID | Feature | Priority |
|---|---|---|
| FR-36 | Configurable Subscription Plans | Must Have |
| FR-37 | Airtel Money Payment | Must Have |
| FR-38 | TNM Mpamba Payment | Must Have |
| FR-39 | Stripe (card) Payment | Should Have |
| FR-40 | Subscription Management (upgrade/cancel) | Must Have |
| FR-41 | Payment History & Invoices | Should Have |
| FR-42 | Auto-Renewal | Must Have |
 
### 3.8 Admin Dashboard
 
| ID | Feature | Priority |
|---|---|---|
| FR-43 | Content Upload (VOD, podcasts, assets) | Must Have |
| FR-44 | Stream Management (add/edit/remove channels) | Must Have |
| FR-45 | Access Control Toggle (free/premium) | Must Have |
| FR-46 | Programme Scheduling | Must Have |
| FR-47 | User Management | Must Have |
| FR-48 | Analytics Dashboard | Should Have |
| FR-49 | Push Notification Sender | Should Have |
| FR-50 | Branding Configuration (logo, colors, name) | Must Have |
 
### 3.9 Notifications
 
| ID | Feature | Priority |
|---|---|---|
| FR-51 | Push Notifications | Should Have |
| FR-52 | In-App Notifications | Should Have |
| FR-53 | Notification Preferences | Nice to Have |
 
---
 
## 4. Non-Functional Requirements
 
### 4.1 Performance
| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Stream Start Time | < 5 seconds on stable connection |
| NFR-02 | App Launch Time | < 3 seconds cold start |
| NFR-03 | API Response Time | < 500ms under normal load |
| NFR-04 | Concurrent Users | 10,000 simultaneous streams |
| NFR-05 | Buffering Rate | < 1% of total watch time |
 
### 4.2 Reliability
| ID | Requirement | Target |
|---|---|---|
| NFR-06 | Uptime | 99.5% (max ~44hrs downtime/year) |
| NFR-07 | Graceful Degradation | Error shown, no crash on stream failure |
| NFR-08 | Auto-Recovery | Streaming server restarts within 60s |
| NFR-09 | Data Backup | Daily backups, 30-day retention |
 
### 4.3 Security
| ID | Requirement | Target |
|---|---|---|
| NFR-10 | Encryption | TLS 1.2+; bcrypt passwords |
| NFR-11 | Stream Protection | Premium URLs signed/tokenized |
| NFR-12 | Auth Security | JWT RS256 signed |
| NFR-13 | Rate Limiting | API rate limits enforced |
| NFR-14 | Payment Security | PCI-compliant providers only |
 
### 4.4 Usability
| ID | Requirement | Target |
|---|---|---|
| NFR-15 | Onboarding | Content found within 2 minutes of install |
| NFR-16 | Accessibility | System font scaling + high contrast |
| NFR-17 | Localization | Config-based i18n system |
| NFR-18 | Offline Messaging | Clear offline state messages |
 
### 4.5 Scalability
| ID | Requirement | Target |
|---|---|---|
| NFR-19 | Horizontal Scaling | Docker/K8s containerized |
| NFR-20 | Multi-Broadcaster | Config-based, no code changes per deployer |
| NFR-21 | Open Source | MIT licensed, modular, well-commented |
| NFR-22 | CI/CD | Automated testing & deployment from day one |
 
---
 
## 5. Key Use Cases
 
### UC-01 — Watch Live TV
- **Actor:** Free/Premium User
- **Flow:** Open app → Tap TV tab → Select channel → Stream plays
- **Post-condition:** Stream playing with now-playing info visible
### UC-02 — Subscribe to Premium
- **Actor:** Free User
- **Flow:** Hit premium content → Upgrade prompt → Select plan → Pay (Airtel/Stripe) → Access unlocked
- **Post-condition:** Account upgraded; premium content accessible
### UC-03 — Upload VOD Content
- **Actor:** Content Manager / Super Admin
- **Flow:** Dashboard → VOD → Upload → Fill metadata → Set access → Publish → Live in app
- **Post-condition:** VOD available per configured access level
### UC-04 — Listen to Podcast
- **Actor:** Free/Premium User
- **Flow:** Podcasts tab → Browse → Select episode → Play → Background audio continues
- **Post-condition:** Episode playing with lock screen controls visible
---
 
## 6. Constraints & Assumptions
 
**Constraints:**
- Android 8.0+ and iOS 13.0+ minimum
- HLS protocol for all live stream delivery
- Malawian Kwacha (MWK) must be supported
- Admin dashboard is web-only
- Minimum bandwidth: 1 Mbps audio / 2 Mbps low-quality video
**Assumptions:**
- Broadcaster provides their own RTMP/HLS ingest endpoints
- Deploying broadcaster owns rights to all content
- Test devices available for both Android and iOS
- Payment providers offer sandbox environments for testing
---
 
## 7. Requirements Summary
 
| Priority | Count | Meaning |
|---|---|---|
| Must Have | 35 | MVP — cannot launch without these |
| Should Have | 14 | Important; target v1.1 |
| Nice to Have | 4 | Future — v2.0+ |
 
---
 
**Next:** [Stage 3 — System Design](Stage-3-System-Design)
 
---
*[← Back to Home](Home)*