<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📡 OpenAir — Open Source Broadcaster Streaming Platform</h1>
<blockquote>
<p><strong>OpenAir</strong> is a free, open-source, cross-platform mobile streaming application that any TV station, radio network, or media organization can deploy, self-host, and customize.</p>
</blockquote>
<p><strong>Repository:</strong> <a href="https://github.com/TgkCapture/openair">github.com/TgkCapture/openair</a>
<strong>Maintained by:</strong> <a href="https://github.com/TgkCapture">TgkCapture</a>
<strong>License:</strong> MIT
<strong>Status:</strong> 🚧 In Active Development</p>
<hr>
<h2>🌍 What is OpenAir?</h2>
<p>OpenAir lets any broadcaster offer their audience a modern mobile experience — live TV, live radio, VOD, podcasts, and more — through a single configurable app available on both Android and iOS.</p>
<p><strong>Key highlights:</strong></p>
<ul>
<li>📺 Live TV &amp; Radio streaming (HLS/RTMP)</li>
<li>🎬 Video on Demand (VOD) &amp; Podcasts</li>
<li>💰 Freemium model — admins control what is free vs. paid</li>
<li>🛠️ Self-hosted &amp; fully configurable per broadcaster</li>
<li>🌐 Cross-platform — Android &amp; iOS from a single Flutter codebase</li>
<li>⚙️ Admin dashboard for content &amp; subscription management</li>
</ul>
<hr>
<h2>🏗️ Tech Stack</h2>

Layer | Technology
-- | --
Mobile App | Flutter (Dart)
Backend / API | Go (Golang)
Streaming | Nginx-RTMP + HLS
Database | PostgreSQL
Cache | Redis
CDN | Cloudflare / AWS CloudFront
Media Storage | AWS S3 / Backblaze B2
Admin Dashboard | React.js
Auth | JWT + OAuth2
Payments | Airtel Money · TNM Mpamba · Stripe


<hr>
<h2>📂 Repository Structure</h2>
<pre><code>openair/
├── mobile/          # Flutter mobile app (Android + iOS)
├── backend/         # Go API server
├── streaming/       # Nginx-RTMP + HLS config
├── admin/           # React.js admin dashboard
├── docs/            # Formal SDLC documents (.docx)
│   ├── Stage1_Planning.docx
│   ├── Stage2_Requirements.docx
│   └── ...
├── docker/          # Docker &amp; deployment configs
└── README.md
</code></pre>
<hr>
<h2>🚀 Getting Started (Coming Soon)</h2>
<p>Setup and deployment guides will be added as development progresses.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>OpenAir is open to contributions. Please read the <code>CONTRIBUTING.md</code> file before submitting pull requests.</p>
<hr>
<p><em>OpenAir Wiki — maintained by <a href="https://github.com/TgkCapture">TgkCapture</a></em></p></body></html><!--EndFragment-->
</body>
</html># 📡 OpenAir — Open Source Broadcaster Streaming Platform

> **OpenAir** is a free, open-source, cross-platform mobile streaming application that any TV station, radio network, or media organization can deploy, self-host, and customize.

**Repository:** [[github.com/TgkCapture/openair](https://github.com/TgkCapture/openair)](https://github.com/[TgkCapture](https://github.com/TgkCapture)/openair)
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
| 1 | Planning | ✅ Complete | [[Stage 1 — Planning](https://claude.ai/chat/Stage-1-Planning)](Stage-1-Planning) |
| 2 | Requirements Analysis | 🚧 In Progress | [[Stage 2 — Requirements](https://claude.ai/chat/Stage-2-Requirements)](Stage-2-Requirements) |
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

*OpenAir Wiki — maintained by [[TgkCapture](https://github.com/TgkCapture)](https://github.com/TgkCapture)*
