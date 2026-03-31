# free-for-cli

> A curated list of **free-tier cloud services** that you can use entirely from the **command line** — no GUI, no browser, no credit card.

Built for developers who work from terminals, SSH sessions, CI/CD pipelines, and headless servers.

**Why this list?** Most "free tier" lists include services that require a web dashboard. This one is filtered for CLI/API-first access — every service listed here can be set up and used with `curl`, `rclone`, a CLI tool, or a standard protocol (S3, WebDAV, SFTP, SMTP).

---

## Contents

- [Object Storage (S3-compatible)](#object-storage-s3-compatible)
- [Cloud Storage (WebDAV / rclone)](#cloud-storage-webdav--rclone)
- [FTP / SFTP Storage](#ftp--sftp-storage)
- [Databases](#databases)
- [Serverless / Edge Functions](#serverless--edge-functions)
- [Static Hosting](#static-hosting)
- [AI / ML APIs](#ai--ml-apis)
- [Email](#email)
- [DNS](#dns)
- [Monitoring](#monitoring)
- [CI/CD](#cicd)
- [Dead or Removed Free Tiers](#-dead-or-removed-free-tiers)

---

## Object Storage (S3-compatible)

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [Backblaze B2](https://www.backblaze.com/cloud-storage) | 10 GB, 1 GB/day egress | S3 API, rclone, curl | No |
| [IDrive e2](https://www.idrive.com/s3-storage-e2/) | 10 GB, free egress | S3 API, rclone, aws-cli | No |
| [Filebase](https://filebase.com) | 5 GB (IPFS), 1000 files | S3 API, rclone | No |
| [Supabase Storage](https://supabase.com) | 1 GB files, 5 GB egress | S3 API, REST, supabase CLI | No |

## Cloud Storage (WebDAV / rclone)

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [Blomp](https://blomp.com) | 40 GB (+40 GB per referral) | rclone (Swift), OpenStack API | No |
| [InfiniCLOUD](https://infini-cloud.net/en/) | 20 GB (+5 GB invite bonus) | WebDAV, rclone, REST API | No |
| [MEGA](https://mega.io) | 20 GB | rclone, megatools CLI | No |
| [Drime](https://drime.cloud) | 20 GB | rclone (native, v1.73+) | No |
| [Filen.io](https://filen.io) | 10 GB | rclone, Filen CLI (WebDAV/S3 server) | No |
| [pCloud](https://www.pcloud.com) | 10 GB | rclone, WebDAV | No |
| [Dropbox](https://www.dropbox.com) | 2 GB | rclone, Dropbox API | No |

## FTP / SFTP Storage

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [ftpGrid](https://ftpgrid.com) | 100 MB | ftp, sftp, scp, curl | No |

## Databases

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [TiDB Serverless](https://tidbcloud.com) | 25 GiB row + 25 GiB columnar | mysql CLI | No |
| [Turso](https://turso.tech) | 9 GB, 500 databases | turso CLI, libSQL, HTTP API | No |
| [CockroachDB](https://cockroachlabs.com) | 5 GiB | psql, cockroach CLI | No |
| [Neon](https://neon.tech) | 0.5 GiB, serverless Postgres | psql, any Postgres client | No |
| [Supabase](https://supabase.com) | 500 MB Postgres + Auth + Storage | psql, supabase CLI, REST | No |
| [Upstash](https://upstash.com) | 256 MB Redis, 10K cmd/day | redis-cli, REST API | No |
| [Cloudflare KV](https://developers.cloudflare.com/kv/) | 1 GB, 100K reads/day | wrangler CLI, REST API | No |

> **Note:** Supabase free projects pause after 7 days of inactivity. Neon auto-suspends compute but keeps data.

## Serverless / Edge Functions

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [Cloudflare Workers](https://workers.cloudflare.com) | 100K req/day, 10ms CPU | wrangler CLI, curl API | No |
| [Cloudflare Pages](https://pages.cloudflare.com) | 500 builds/mo, unlimited bandwidth | wrangler CLI, git push | No |
| [Netlify Functions](https://www.netlify.com) | 125K req/mo, 100 hrs compute | netlify CLI, git push | No |
| [Vercel](https://vercel.com) | 6000 build min/mo, 100 GB bandwidth | vercel CLI, git push | No |
| [Deno Deploy](https://deno.com/deploy) | 100K req/day, 1 GB bandwidth | deployctl CLI, git push | No |

> **Note:** Vercel free tier is for non-commercial use only.

## Static Hosting

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [GitHub Pages](https://pages.github.com) | Unlimited (public repos) | git push, GitHub Actions | No |
| [GitLab Pages](https://docs.gitlab.com/ee/user/project/pages/) | 400 CI min/mo, 10 GB | git push, GitLab CI | No |
| [Surge.sh](https://surge.sh) | 1 project, unlimited bandwidth | `surge` CLI | No |

## AI / ML APIs

### Permanently Free (no trial, no CC)

| Service | Free Tier | Models | CLI Access |
|---------|-----------|--------|------------|
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | 10K neurons/day | 89 models (LLM, image, STT, TTS) | curl, wrangler |
| [OpenRouter](https://openrouter.ai) | 28 free models, 50 req/day | Qwen3, Nemotron, Llama 3, Gemma 3 | curl (OpenAI-compatible) |
| [GitHub Models](https://github.com/marketplace/models) | Varies by model | GPT-4o, Llama 3.1, DeepSeek | curl (OpenAI-compatible) |
| [Google AI Studio](https://aistudio.google.com) | Gemini 2.5 Pro (5 RPM) | Gemini Pro/Flash/Lite | curl (OpenAI-compatible) |
| [Cerebras](https://cloud.cerebras.ai/) | 1M tokens/day | GPT-OSS 120B, Qwen3 235B | curl (OpenAI-compatible) |
| [Groq](https://console.groq.com) | 14.4K req/day (8B models) | 20+ (Llama 3, Qwen3, Whisper) | curl (OpenAI-compatible) |
| [Mistral](https://console.mistral.ai/) | 1B tokens/month | Mistral Small/Medium/Large | curl (OpenAI-compatible) |
| [Cohere](https://cohere.com) | 1K req/month | Command R/R+, Aya, embeddings | curl, Cohere SDK |
| [HuggingFace](https://huggingface.co) | Serverless inference | Thousands of models | curl, HF API |

### Trial Credits (one-time, no CC)

| Service | Credits | Notes |
|---------|---------|-------|
| [Baseten](https://app.baseten.co) | $30 | Any model |
| [Inference.net](https://inference.net) | $1 + $25 (survey) | Open models |
| [AI21](https://studio.ai21.com) | $10 / 3 months | Jamba |
| [SambaNova](https://cloud.sambanova.ai) | $5 / 3 months + free tier | Llama, Qwen |

## Email

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [Resend](https://resend.com) | 100 emails/day, 3000/mo | curl REST API | No |
| [Gmail SMTP](https://mail.google.com) | Standard Gmail limits | IMAP/SMTP (Python, curl) | No |

## DNS

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [Cloudflare DNS](https://dash.cloudflare.com) | Unlimited zones | API, wrangler CLI | No |
| [DuckDNS](https://www.duckdns.org) | 5 subdomains (.duckdns.org) | curl API | No |
| [is-a.dev](https://is-a.dev) | 1 subdomain (.is-a.dev) | GitHub PR | No |
| [EU.org](https://nic.eu.org) | 1 free .eu.org domain | Email registration | No |

## Monitoring

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [UptimeRobot](https://uptimerobot.com) | 50 monitors, 5-min intervals | REST API | No |
| [BetterStack](https://betterstack.com/uptime) | 10 monitors, 3-min intervals | REST API | No |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Unlimited (self-hosted) | Docker, REST API | No |

## CI/CD

| Service | Free Tier | CLI Access | CC Required |
|---------|-----------|------------|:-----------:|
| [GitHub Actions](https://github.com/features/actions) | 2000 min/mo (unlimited public) | gh CLI, git push | No |
| [GitLab CI](https://gitlab.com) | 400 min/mo, 10 GB storage | git push | No |

---

## ❌ Dead or Removed Free Tiers

Services commonly listed elsewhere that **no longer offer usable free tiers**:

| Service | What Happened |
|---------|---------------|
| PlanetScale | Killed free tier (March 2024) |
| Heroku | Killed free tier (November 2022) |
| Storj | Killed free tier (April 2024) |
| Fly.io | Free tier → 2-hour trial only |
| Railway | One-time $5 credit, then paid |
| Render | Only static sites free now |
| Tebi.io | Shut down (March 2026) |
| ElephantSQL | Shut down (January 2025) |

---

## Contributing

Found a service that should be on this list? Open an issue or PR. Requirements:
- Permanent free tier (no trials that auto-convert to paid)
- No credit card required
- Accessible via CLI, API, or standard protocol
- Actually works (we verify each service)

## License

[CC0 1.0](LICENSE) — Public Domain
