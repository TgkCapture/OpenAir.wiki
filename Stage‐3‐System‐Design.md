# Stage 3 — System Design
 
**Status:** ✅ Complete
**Date:** April 2026
**Author:** [TgkCapture](https://github.com/TgkCapture)
**Document:** [`docs/Stage3_SystemDesign.docx`](../docs/Stage3_SystemDesign.docx)
 
---
 
## 1. System Architecture
 
OpenAir follows a layered, service-oriented architecture deployable on AWS, Linode, DigitalOcean, or self-hosted infrastructure.
 
| Layer | Components | Responsibility |
|---|---|---|
| Client | Flutter mobile app (Android + iOS) | UI, media playback, theme switching |
| CDN + Gateway | Cloudflare CDN, Nginx reverse proxy | TLS, rate limiting, routing |
| Auth Middleware | Go JWT middleware | Token validation on every protected request |
| Core Services | Auth, Content, User, Billing (Go) | Business logic |
| Data Layer | PostgreSQL, Redis, S3/B2 | Storage, caching, media files |
| Integrations | FCM, Airtel Money, Mpamba, Stripe | Notifications, payments |
 
### Architecture decisions
 
| Decision | Choice | Rationale |
|---|---|---|
| Mobile | Flutter | Single codebase Android + iOS |
| Backend | Go (Golang) | Native concurrency for streaming |
| Database | Single PostgreSQL | Simpler ops; MVP-sufficient |
| Streaming | HLS over RTMP ingest | Widest device compatibility + ABR |
| Hosting | Provider-agnostic (Docker) | Open-source deployability |
| Notifications | Firebase FCM | Free tier, reliable, cross-platform |
| Theme | Dark + Light (user-switchable) | Accessibility + modern UX standard |
 
---
 
## 2. Component Design
 
### 2.1 Flutter mobile app (BLoC pattern)
 
| Module | Package | Responsibility |
|---|---|---|
| Video player | better_player | HLS, ABR, fullscreen |
| Audio player | just_audio + audio_service | Radio, podcast, background audio |
| State management | flutter_bloc | Auth, content, playback, theme |
| Navigation | go_router | Deep links, declarative routing |
| Networking | dio + retrofit | HTTP + JWT injection |
| Notifications | firebase_messaging | FCM token + foreground/bg handling |
| Payments | custom + flutter_inapp_purchase | Airtel/Mpamba/Stripe checkout |
| Theme | ThemeData + shared_preferences | Persisted dark/light toggle |
 
### 2.2 Go backend services
 
```
/api/v1/
  /auth          — register, login, refresh, logout
  /channels      — list, stream URL (signed)
  /vod           — catalogue, stream URL (signed)
  /podcasts      — list, episodes
  /schedule      — EPG by channel
  /users         — profile, history, prefs
  /subscriptions — create, view, cancel
  /payments      — history, invoices
  /admin/*       — protected admin routes
```
 
### 2.3 Streaming pipeline
 
```
Broadcaster encoder (OBS / hardware)
    ↓ RTMP push
Nginx-RTMP ingest server
    ↓ FFmpeg transcode
HLS tiers: 1080p (4Mbps) · 480p (1.5Mbps) · 240p (600kbps)
    ↓ HLS segments + .m3u8 master playlist
Cloudflare CDN → Mobile client (ABR auto-selects quality)
 
Premium streams: signed URL token (HMAC-SHA256, 2hr expiry)
Radio: audio-only HLS (AAC 128kbps), background-safe
VOD/Podcasts: S3/B2 → FFmpeg → CDN
```
 
---
 
## 3. Database Schema
 
Single PostgreSQL database. All IDs = UUID. Timestamps = UTC.
 
| Table | Foreign Keys | Key Columns |
|---|---|---|
| users | — | email, password_hash, role, is_active |
| subscriptions | user_id | plan, status, payment_method, starts_at, expires_at |
| channels | — | name, type (tv\|radio), stream_url, is_premium |
| content | channel_id | title, type (vod\|promo), file_url, is_premium |
| podcasts | — | title, artwork_url, is_premium |
| episodes | podcast_id | title, audio_url, duration_secs, is_premium |
| programmes | channel_id | title, starts_at, ends_at |
| payments | user_id, subscription_id | amount, currency, provider, status |
| notifications | user_id | title, body, is_read, sent_at |
| watch_history | user_id, content_id | progress_secs, last_watched_at |
| fcm_tokens | user_id | token, device_type |
 
### Key indexes
- `users(email)` — unique, fast login
- `subscriptions(user_id, status)` — premium check on every request
- `content(channel_id, type, is_premium)` — catalogue queries
- `episodes(podcast_id, published_at DESC)` — episode listings
- `programmes(channel_id, starts_at)` — EPG range queries
---
 
## 4. API Design
 
Base path: `/api/v1/` — Auth: `Bearer <JWT>` header
 
### Response envelope
```json
{ "success": true, "data": { ... }, "error": null, "meta": { "page": 1, "total": 100 } }
```
 
### Core endpoints (selected)
 
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | /auth/register | Public | Register new user |
| POST | /auth/login | Public | Login, returns JWT |
| GET | /channels | Public | List all channels |
| GET | /channels/:id/stream | User | Signed HLS URL |
| GET | /vod | Public | VOD catalogue |
| GET | /vod/:id/stream | User | Signed VOD stream URL |
| GET | /podcasts | Public | List podcasts |
| GET | /schedule/:channel_id | Public | Programme guide |
| GET | /users/me | User | Current user profile |
| POST | /subscriptions | User | Create subscription |
| DELETE | /subscriptions/me | User | Cancel subscription |
| POST | /admin/channels | Admin | Create channel |
| PATCH | /admin/content/:id/access | Admin | Toggle free/premium |
| POST | /admin/notify | Admin | Send push notification |
 
### Error codes
 
| Status | Code | Meaning |
|---|---|---|
| 401 | UNAUTHORIZED | Missing/invalid JWT |
| 403 | PREMIUM_REQUIRED | Content needs subscription |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | NOT_FOUND | Resource not found |
| 429 | RATE_LIMITED | Too many requests |
 
---
 
## 5. Security Design
 
| Area | Implementation |
|---|---|
| Transport | TLS 1.2+ via Cloudflare/Nginx + HSTS |
| Auth | JWT RS256, 24hr access / 30-day refresh (HttpOnly cookie) |
| Passwords | bcrypt cost 12 |
| Streams | Signed HMAC-SHA256 URLs, 2hr expiry |
| Rate limiting | 100 req/min public; 20 req/min auth endpoints |
| SQL | Parameterized queries only — no raw SQL |
| Payments | PCI-compliant providers — no card data stored |
| Admin | role=admin JWT claim enforced at middleware |
| Secrets | Environment variables only — never in code |
 
---
 
## 6. Hosting Strategy
 
| Provider | Config | Notes |
|---|---|---|
| AWS | EC2 + RDS + S3 + CloudFront | Most scalable |
| Linode | 4GB VM + Managed PG + Object Storage | Good for MBC initial deploy |
| DigitalOcean | Droplet + Managed DB + Spaces | Developer-friendly |
| Self-hosted | Any Linux, 4GB RAM / 4 vCPU min | Full control |
 
### Docker Compose services
```yaml
services:
  api:          # Go backend
  postgres:     # PostgreSQL
  redis:        # Cache + sessions
  nginx-rtmp:   # Streaming ingest
  admin:        # React admin dashboard
  adminer:      # DB UI (dev only)
```
 
### CI/CD (GitHub Actions)
1. Push to `main` triggers workflow
2. Run `go test ./...` + `flutter test`
3. Build Docker images → push to `ghcr.io/TgkCapture/openair`
4. Auto-deploy to staging on green tests
5. Manual approval required for production
---
 
## 7. UI/UX Design
 
### Design system
 
| Element | Dark | Light |
|---|---|---|
| Background | #0F0F0F / #1A1A1A | #FFFFFF / #F5F5F5 |
| Primary color | #E63946 (configurable) | #E63946 |
| Text primary | #FFFFFF | #111111 |
| Typography | Inter 700 headings / 400 body | same |
| Border radius | 8px cards, 24px buttons | same |
 
### Navigation structure
Bottom bar: **Home · TV · Radio · Library · Profile**
Persistent mini-player slides up when media is active — expandable to full screen.
 
### Key screens
- **Home** — featured live banner, channel row, VOD categories, promo cards
- **TV / Radio** — channel grid with live status; tap to stream
- **VOD** — searchable catalogue, category tabs, thumbnail grid
- **Podcasts** — series cards, episode list, progress indicators
- **Schedule** — horizontal scrollable EPG grid per channel
- **Player** — fullscreen, ABR quality selector, PiP mode
- **Profile** — subscription, watch history, theme toggle
- **Paywall** — plan comparison + payment method selection
---
 
## 8. Deliverables Checklist
 
- [x] System architecture diagram
- [x] Architecture decisions log
- [x] Component design (Flutter, Go, Streaming, Admin)
- [x] Database schema (11 tables)
- [x] Entity Relationship Diagram (ERD)
- [x] API specification (21 endpoints)
- [x] Security design
- [x] Hosting strategy (multi-provider)
- [x] Docker Compose structure
- [x] CI/CD pipeline plan
- [x] UI/UX design system + key screens
---
 
**Next:** [Stage 4 — Implementation](Stage-4-Implementation)
 
---
*[← Back to Home](Home)*