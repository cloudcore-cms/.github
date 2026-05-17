# Cloudcore CMS

**A headless CMS built entirely on Cloudflare's edge infrastructure.**

Cloudcore CMS runs on Cloudflare Workers with D1 (SQLite), R2 (object storage), and KV (cache) — no origin servers, no containers, no cold starts. One Worker, one database, deployed globally.

---

## Repositories

### Core

| Repository | Description |
|---|---|
| [cloudcore-cms](https://github.com/cloudcore-cms/cloudcore-cms) | The CMS — block-based content editor, 5 auth methods, RBAC, media library, audit logging |
| [cloudcore-api](https://github.com/cloudcore-cms/cloudcore-api) | Read-only public API Worker — zero write operations, rate limited, CORS-ready |
| [cloudcore](https://github.com/cloudcore-cms/cloudcore) | Architecture reference and monorepo documentation |

### Frontend Starters

| Repository | Framework | Description |
|---|---|---|
| [cloudcore-next](https://github.com/cloudcore-cms/cloudcore-next) | Next.js | App Router starter with SSR/SSG, TailwindCSS, one-click deploy |
| [cloudcore-react](https://github.com/cloudcore-cms/cloudcore-react) | React + Vite | SPA starter with React Query, React Router, TailwindCSS |
| [cloudcore-astro](https://github.com/cloudcore-cms/cloudcore-astro) | Astro | Static site generator, zero JS by default, TailwindCSS |

### Extensions

| Repository | Description |
|---|---|
| [cloudcore-ecom](https://github.com/cloudcore-cms/cloudcore-ecom) | E-commerce module — products, subscriptions, Stripe & PayPal integration |
| [cloudcore-mcp](https://github.com/cloudcore-cms/cloudcore-mcp) | Model Context Protocol server — manage your CMS from Claude, Cursor, or Windsurf |
| [cloudcore-auth](https://github.com/cloudcore-cms/cloudcore-auth) | Authentication plugin (session-based admin auth) |

### Documentation

| Repository | Description |
|---|---|
| [cloudcore-cms.github.io](https://github.com/cloudcore-cms/cloudcore-cms.github.io) | Documentation & marketing site — [cloudcore-cms.github.io](https://cloudcore-cms.github.io/) |

---

## Tech Stack

- **Runtime:** Cloudflare Workers (V8 isolates, deployed to 300+ edge locations)
- **Database:** Cloudflare D1 (SQLite at the edge)
- **Storage:** Cloudflare R2 (S3-compatible object storage)
- **Framework:** Hono + Drizzle ORM + Zod
- **Admin UI:** React + Vite + TailwindCSS + Tiptap
- **Language:** TypeScript throughout
- **Testing:** Vitest

## Features

- **Block-based content** — 13 block types including WYSIWYG, code, image, video, embed, and more
- **5 authentication methods** — Password, Passkeys (WebAuthn), Magic Links, GitHub OAuth, Google OAuth
- **Role-based access control** — Admin, Editor, Contributor
- **Media library** — R2 storage with magic byte validation and SVG sanitization
- **Revision history** — Full content versioning
- **Audit logging** — With sensitive field redaction
- **Public API** — Separate read-only Worker for serving published content
- **AI integration** — MCP server for managing content through AI assistants
- **E-commerce** — Products, subscriptions, Stripe & PayPal (no PCI scope)
- **0 npm audit vulnerabilities**

## Architecture

```
Internet --> cloudcore-api (public, read-only) --> D1 / R2
                                                      ^
Cloudflare Access --> cloudcore-cms (admin)  ----------|
                                                      |
AI Tools (MCP) --> cloudcore-mcp ----> cloudcore-cms --|
```

The CMS sits behind Cloudflare Access. The public API is a separate Worker with zero write capabilities — no auth endpoints, no admin routes, no mutations. Frontend starters connect to the public API.

## Security

- PBKDF2-SHA512 password hashing (210,000 iterations)
- SHA-256 hashed session tokens with timing-safe comparison
- CSRF protection (header + Origin + SameSite=Strict cookies)
- Rate limiting on all endpoints
- File upload validation (magic bytes + MIME whitelist)
- SVG sanitization on upload
- 10MB request body limit
- Comprehensive audit logging with field redaction

## Deploy

The CMS deploys as a single Cloudflare Worker. Frontend starters deploy to Cloudflare Pages, Vercel, or Netlify.

```bash
# CMS
git clone https://github.com/cloudcore-cms/cloudcore-cms
cd cloudcore-cms
npm install
npx wrangler deploy

# Frontend (pick one)
git clone https://github.com/cloudcore-cms/cloudcore-next   # Next.js
git clone https://github.com/cloudcore-cms/cloudcore-react   # React + Vite
git clone https://github.com/cloudcore-cms/cloudcore-astro   # Astro
```

## Links

- **Documentation:** [cloudcore-cms.github.io](https://cloudcore-cms.github.io/)
- **GitHub:** [github.com/cloudcore-cms](https://github.com/cloudcore-cms)

## License

MIT
