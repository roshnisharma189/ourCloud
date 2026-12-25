
# 🗄️ourCloud
**ourcloud** is a Cloudinary-like distributed video storage and streaming platform built completely from scratch (no AWS S3, Google Cloud, or MinIO). Developers sign up on the dashboard, get API keys, and use the lightweight SDK to let users securely upload massive videos and stream them smoothly in any network condition.

**How it works:** Browser uploads **10 MB resumable chunks** directly to the Gateway using a temporary **signed URL** → **Kafka** triggers an **FFmpeg** worker to transcode the video into **360p/720p/1080p HLS** segments → **9 storage nodes across 3 zones** store data using **3× replication** and **5+4 Reed-Solomon erasure coding** → **Redis heartbeats** and a background **scrubber** detect dead nodes or bit rot and automatically repair data.




## 🛠️ Tech Stack

🖥️ Frontend: React, TypeScript, Vite, Tailwind CSS, React Router, hls.js, HTML5, CSS3, JavaScript

🖥️ Backend: Node.js (ES Modules), Express 5, Custom Node.js SDK (sdk/)

🎥 Video Processing: FFmpeg, HLS

📊 Databases & Cache: MongoDB (Mongoose), Redis

📨 Message Queue: Apache Kafka (kafkajs)

🔒 Security: JWT, HMAC-SHA256 (Signed URLs), AES-256-GCM (Encryption), scrypt (Password Hashing), SHA-256 (Checksums)

💾 Storage: Custom 9-Node Distributed Storage (Reed-Solomon 5+4 Erasure Coding)

🐳 DevOps & Tools: Docker (MongoDB, Redis, Kafka containers)

## 📌 Key Features

- **Custom Storage:** Built 9 custom storage nodes from scratch that verify every file before safely saving it to disk.
- **Strong Security & Roles:** Protects passwords, encrypts API secrets, supports role-based keys (`admin`, `upload`, `read`), and lets users log out everywhere at once.
- **Resumable Uploads:** Splits big videos into chunks with integrity checks—if the internet drops, uploads pick up right where they left off, and abandoned uploads are cleaned up automatically.
- **Smooth Adaptive Streaming (HLS):** Automatically creates `360p`, `720p`, and `1080p` video versions so playback adjusts smoothly to any internet speed.
- **Self-Healing Storage (5+4 Erasure Coding):** Spreads video data across 9 nodes so it keeps playing smoothly and rebuilds missing pieces even if up to 4 nodes go down.
- **Developer Dashboard:** A React + TypeScript web app to manage accounts, create/revoke API keys, track live video processing, and watch videos directly in the browser.
## ⚙️How it works
1. On the dashboard, **sign up** as `aman-app`, then go to **API Keys** → create an **upload** key and copy the `.env` block.
2. Paste it into `aman-demo/.env` and restart Aman's app.
3. Upload a lecture at `localhost:4000`.
4. Watch it appear on the dashboard's **Videos** page as UPLOADING → PROCESSING → READY, refreshing by itself, then click **Play**.
5. **Revoke** the key and try another upload from Aman's app: it fails with 401.
6. **Log out everywhere** with two browser tabs open: the other tab is sent to the login page on its next request.
## 🏗️ Architecture

```text
                        ┌──────────────────────┐
                        │  Customer Backend    │
                        │ (aman-demo + SDK)    │
                        │ signs upload URLs    │
                        └──────────┬───────────┘
                                   │ 1. Signed URL (no secret sent to browser)
                                   ▼
  ┌──────────────┐      ┌──────────────────────┐      ┌──────────────────────────────┐
  │   Browser    │─────▶│       Gateway        │─────▶│   9 Storage Nodes (3 Zones)  │
  │ Upload /Play │      │   (Express 5 API)    │      │ Zone A: A1  A2  A3           │
  └──────────────┘      │   stores nothing     │      │ Zone B: B1  B2  B3           │
                        └──┬───────┬────────┬──┘      │ Zone C: C1  C2  C3           │
                           │       │        │         └──────────────▲───────────────┘
                 jobs      │       │        │                        │
            ┌──────────────┘       │        └─────────────┐          │
            ▼                      ▼                      ▼          │
   ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐ │
   │      Kafka      │    │     MongoDB     │    │      Redis      │ │
   │ video.uploaded  │    │ accounts, keys, │    │ node heartbeats │ │
   │   blob.check    │    │ videos, blobs   │    │  & repair locks │ │
   └────────┬────────┘    └─────────────────┘    └─────────────────┘ │
            │                                                        │
            ├───────────────────────────────┐                        │
            ▼                               ▼                        │
  ┌───────────────────┐           ┌───────────────────┐              │
  │ Processing Worker │           │    Maintenance    │──────────────┘
  │  (FFmpeg → HLS)   │           │ Monitor, Repair   │
  │  360p/720p/1080p  │           │   & Scrubber      │
  └───────────────────┘           └───────────────────┘

  
