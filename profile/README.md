# Contrihub / ThaHub

ThaHub is a creator content platform: creators publish channels and videos, fans browse, subscribe and unlock content with tokens, and uploads are processed, advertised and posted by a small fleet of Go services sharing one Postgres database, Redis, RabbitMQ and Cloudflare R2 / MinIO / AWS storage.

## Repos

### Core platform

| Repo | What it is | Talks to |
|---|---|---|
| [thehub-api](https://github.com/joincontrihub/thehub-api) | Main backend API (Go/Echo, port 8081, `api.*`). Accounts, channels, content, playlists, chat, payments, moderation, search. | Postgres, Redis, R2/MinIO/Glacier, StreamForge, Omnicom, thahub-bot, SimpDB (leak checks), disposable payments/email APIs |
| [thahub-app](https://github.com/joincontrihub/thahub-app) | Website/app (Next.js 14, port 3001, `app.thahub.lol` / `.su` / `thecove.lol` / `contrihub.lol`). | thehub-api, Supabase auth, Umami, SigNoz |
| [runway](https://github.com/joincontrihub/runway) | Landing/marketing site (Next.js) on the apex domains; links into the app. | thehub-app URLs only |
| [streamforge](https://github.com/joincontrihub/streamforge) | Video pipeline (gRPC 8081 + RabbitMQ workers + ffmpeg): uploads, imports, transfer, HLS transcode, thumbnails, fingerprints, notifications. | thehub-api, RabbitMQ, Postgres, Redis, storage, Omnicom, megars, thahub-bot |
| [omnicom](https://github.com/joincontrihub/omnicom) | Promo ad maker + Telegram support bot (gRPC 8080 + RabbitMQ): watermarks clips, stores promos in R2, posts to Telegram/Twitter/X. | thehub-api, streamforge, RabbitMQ, Postgres, R2, Telegram, Twitter/X |
| [thahub-bot](https://github.com/joincontrihub/thahub-bot) | Discord bot (port 8081, `bot.thahub.lol`): HTTP API for alerts/messages, AI verification interview, aged-role sweep. | Discord, OpenAI, thehub-api, streamforge |
| [dahub](https://github.com/joincontrihub/dahub) | Text-only SEO landing pages (`dahub.lol`) that point visitors to channels on the app. | thehub-api public endpoints, thahub-app links + DMCA list, Umami, Google Search Console |
| [discover](https://github.com/joincontrihub/discover) | Creator discovery service (Go stdlib, port 8080, `discover.thahub.lol`): indexes Fansly/OnlyFans creators, serves search/tags/featured for the Discover page. | Shared Postgres (`discover_*` tables, read-only `channels`), best-creators, Fansly public API, OnlySearch, thahub-app |
| [simpdb](https://github.com/joincontrihub/simpdb) | Leak-checker service (Go/Echo API + Next.js UI, port 8082, `api.simpdb.su` / `simpdb.su`): scrapes SimpCity threads and file hosts (GoFile, Pixeldrain, Bunkr, Turbo, Filester), resolving content metadata/fingerprints for "is this leaked?" checks. | SimpCity + file hosts via fixed-egress VPN, own Postgres/Redis, R2 thumbnails; called by thehub-api (mod leak checks + scrape trigger, API key) for the mod content portal |
| [admin](https://github.com/joincontrihub/admin) | Separate admin portal (Next 16/React 19, Supabase auth with TOTP). | thehub-api |

### Tools & legacy

| Repo | What it is |
|---|---|
| [erome](https://github.com/joincontrihub/erome) | Standalone Erome album poster; reads Omnicom's R2 `ads` bucket and shared Postgres, posts from a residential IP. |
| [megars](https://github.com/joincontrihub/megars) | Rust MEGA download/re-upload helper (RabbitMQ) called by StreamForge. |
| [concat](https://github.com/joincontrihub/concat) | Browser studio for trimming/concatenating video clips. |
| [compressor](https://github.com/joincontrihub/compressor) | Legacy bulk compressor: shrinks stored videos into streaming copies on MinIO/backup storage. |
| [previewgen](https://github.com/joincontrihub/previewgen) | Legacy batch tool to generate posters/previews from MinIO/Glacier for existing content. |
| [lightning](https://github.com/joincontrihub/lightning) | Older Go video pipeline that StreamForge replaced. |
| [thahub](https://github.com/joincontrihub/thahub) | Older Next.js frontend superseded by thahub-app. |
| [prism](https://github.com/joincontrihub/prism) | Small Go video analysis tool (resolution/bitrate checks). |
| [moji](https://github.com/joincontrihub/moji) | Tiny script that turns an emoji image folder into JSON. |
| [reach](https://github.com/joincontrihub/reach) | Empty placeholder repo (bot that reaches out to people). |
| [thehub](https://github.com/joincontrihub/thehub) | Archived original theHub frontend. |

## How it fits together

```
            ┌─────────────┐
            │  thahub-app │──────────────┐
            └─────────────┘              │
             ▲     ▲ links               │ HTTP (API)
             │     │                     ▼
   ┌─────────┘     │            ┌─────────────────┐   gRPC    ┌────────────┐   gRPC   ┌─────────┐
   │   runway      │            │   thehub-api    │──────────▶│ streamforge│─────────▶│ omnicom │
   └───────────────┘            └─────────────────┘           └────────────┘          └─────────┘
   ┌─────────────┐                     │                         │      │                   │
   │   dahub     │──HTTP public API────┘                         │      │ gRPC              │
   └─────────────┘                                               │      ▼                   ▼
                                                                 │   ┌────────┐        ┌─────────┐
   ┌─────────────────────────────────────────────────────────────┴───│ megars │        │ erome   │
   │  shared: PostgreSQL · Redis · RabbitMQ · Cloudflare R2 /     └────────┘        └─────────┘
   │  MinIO / AWS Glacier · Supabase auth                          │
   └───────────────────────────────────────────────────────────────┘
   Every service that alerts staff or posts messages calls ──HTTP──▶ thahub-bot ──▶ Discord

   ┌─────────────┐   HTTP + API key   ┌──────────┐
   │  thehub-api │───────────────────▶│  simpdb  │──▶ SimpCity + file hosts (via VPN)
   └─────────────┘  leak checks/scrape └──────────┘
```

- **Shared data plane:** PostgreSQL, Redis, RabbitMQ and object storage (Cloudflare R2 hot, own MinIO cold/backup, AWS Glacier archive) are shared by the backend services (`thehub-api`, `streamforge`, `omnicom`, tooling). `simpdb` runs its own Postgres, Redis and fixed-egress VPN sidecar, and is exposed to the ThaHub stack as an HTTP service (`api.simpdb.su`, API key).
- **Job flow:** `thehub-api` records uploads/imports and hands them to `streamforge` over gRPC; StreamForge queues them on RabbitMQ, transcode workers produce HLS/thumbnails and can ask `omnicom` for promo clips (which it posts to Telegram/Twitter/X or leaves in R2 for `erome`); `megars` fetches MEGA links for StreamForge.
- **User flow:** `runway` (marketing) → `thahub-app` (Next.js) → `thehub-api` (Echo + Postgres/Redis); auth via Supabase JWTs.
- **SEO flow:** `dahub` (own domain, text-only) reads public API data and links into `thahub-app` channels, using rotating `/channels/<handle>/<hash>` URLs for DMCA-delisted channels.
- **Discovery flow:** `thahub-app`'s `/discover` page calls `discover` for paginated creator search, tags and featured creators. `discover` indexes Fansly creators from best-creators and OnlyFans creators from OnlySearch into the shared Postgres database, refreshes expiring Fansly signed media URLs from Fansly's public API, and unions matching existing ThaHub channels into search results.
- **Moderation / leak-check flow:** the `thahub-app` mod content dashboard asks `thehub-api` for pending uploads, then asynchronously calls `thehub-api`'s leak-check endpoint, which calls `simpdb` (`POST /api/v1/check/leak`, API key) to mark items as leaked (with SimpCity post and file-host links) or not found. If a creator isn't indexed in SimpDB, mods can trigger a SimpCity search + thread scrape from the dashboard (`POST /api/v2/mod/contents/simpdb/scrape` → SimpDB `/api/v1/scrape/search` + `/api/v1/scrape/thread`). SimpDB also resolves Filester links alongside GoFile, Pixeldrain, Bunkr and Turbo.
- **Observability:** SigNoz (OTel collector) for traces/metrics/logs; Sentry for errors; self-hosted Umami for product analytics.
- **Deployment:** All services run on a single Dokploy host (Brasov) via Dockerfiles; `simpdb` is a Dokploy compose stack (API, UI, own Postgres/Redis, VPN sidecar).
