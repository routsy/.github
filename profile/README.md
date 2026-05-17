<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/routsy/.github/main/profile/logo-dark.svg">
    <img alt="Routsy" src="https://raw.githubusercontent.com/routsy/.github/main/profile/logo-light.svg" width="520">
  </picture>
</p>

<p align="center">
  <strong>Advanced PHP framework. Zero external dependencies.</strong><br>
  AI · WebSockets · PWA · NoSQL · Auth · Cache · Queue · Plugins · Admin Panel
</p>

<p align="center">
  <a href="https://github.com/routsy/framework"><img src="https://img.shields.io/badge/framework-v1.0-%234f46e5?style=flat-square" alt="Version"></a>
  <a href="https://github.com/routsy/framework/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
  <a href="https://php.net"><img src="https://img.shields.io/badge/php-%3E%3D8.1-%23777bb4?style=flat-square&logo=php" alt="PHP"></a>
  <a href="https://github.com/routsy/framework/stargazers"><img src="https://img.shields.io/github/stars/routsy/framework?style=flat-square&color=yellow" alt="Stars"></a>
</p>

---

## What is Routsy?

Routsy is a **modern PHP framework** built from the ground up with zero Composer dependencies. It packs everything you need to build web applications, mobile backends, PWAs, and real-time apps — all in native PHP 8.1+.

```php
$app = new Routsy\Routsy($config);
$app->router->get('/hello', fn($req, $res) => $res->json(['hello' => 'world']));
$app->run();
```

No vendor folder bloat. No dependency hell. Just clean, fast, native PHP.

---

## Core Features

| Module | Description |
|---|---|
| 🧭 **Router** | Named routes, groups, subdomains, REST resources, middleware pipeline |
| 🗄️ **Database** | Fluent query builder, schema builder, migrations — MySQL, PostgreSQL, SQLite |
| 🔐 **Security** | CSRF, JWT, AES-256-GCM encryption, rate limiter, XSS/input sanitizer |
| 🧠 **AI** | OpenAI-compatible client (Chat, Vision, Embeddings), prompt templates |
| ⚡ **WebSocket** | Native RFC 6455 server — Pub/Sub, rooms, broadcasting, JWT auth, SSL |
| 📱 **PWA** | Manifest generator, service worker, offline fallback, install prompts |
| 📊 **NoSQL** | Document DB — JSON files, SQLite JSON1, MongoDB (`$gt`, `$in`, `$regex`...) |
| 🔒 **Firewall** | IP blocking, anti-DDoS, SQLi/XSS detection, session hijacking prevention |
| 🗂️ **File Manager** | Upload, thumbnails, S3 storage (AWS/MinIO/R2), media library for blogs |
| 🔑 **Auth** | Login, register, roles, remember-me, password reset, throttle |
| 🔌 **OAuth2** | Google, GitHub, Microsoft, Facebook — full OAuth 2.0 flow |
| 💾 **Cache** | Multi-driver — File, Redis, Memcached, Memory |
| 📧 **Mail** | Native SMTP with TLS/SSL, attachments |
| 🪣 **Queue** | Job queue — File + Database drivers, retry with backoff |
| 🎨 **Views** | Blade-like template engine — layouts, sections, partials |
| ✅ **Validation** | 30+ rules — required, email, unique, confirmed, mimes, file, image... |
| 🛡️ **SSL** | Let's Encrypt, self-signed certs, HSTS, HTTPS enforcement |
| ⚙️ **Performance** | ETags, gzip/brotli, OPcache warmup, query cache, Server-Timing |
| 📋 **Logging** | Multi-channel — File (rotation), Database, Syslog |
| 🖥️ **Admin Panel** | Dashboard, user CRUD, logs viewer, plugin installer from GitHub |
| 💻 **CLI Terminal** | Interactive menu, 25+ commands, DB shell, scaffolding |

---

## Plugins

Routsy has a built-in plugin system. Plugins are installed via the admin dashboard or CLI:

```bash
php bin/routsy install:plugin routsy/plugin-blog
```

| Plugin | Repository | Description |
|---|---|---|
| 📝 **Blog** | [plugin-blog](https://github.com/routsy/plugin-blog) | Posts, categories, tags, comments, RSS, SEO |
| 🔑 **Auth OAuth** | [plugin-auth](https://github.com/routsy/plugin-auth) | Google, GitHub, Microsoft, Facebook social login |
| 📈 **Analytics** | [plugin-analytics](https://github.com/routsy/plugin-analytics) | Visitor tracking, real-time dashboard |
| 💰 **Ad Manager** | [plugin-ads](https://github.com/routsy/plugin-ads) | Ad zones, impressions, clicks, CTR metrics |

---

## Quick Start

```bash
# Create a new project
composer create-project routsy/starter my-app
cd my-app

# Configure
cp .env.example .env
php bin/routsy key:generate

# Start developing
php bin/routsy serve
```

Open http://localhost:8000 — you're ready to build.

---

## Repository Map

| Repository | Contents |
|---|---|
| [**framework**](https://github.com/routsy/framework) | Core — router, database, auth, AI, WebSocket, cache, queue, admin panel, 26 modules |
| [**starter**](https://github.com/routsy/starter) | Project template for `composer create-project` |
| [**docs**](https://github.com/routsy/docs) | Full documentation |
| [**plugin-blog**](https://github.com/routsy/plugin-blog) | Blog plugin |
| [**plugin-auth**](https://github.com/routsy/plugin-auth) | OAuth authentication plugin |
| [**plugin-analytics**](https://github.com/routsy/plugin-analytics) | Visitor analytics plugin |
| [**plugin-ads**](https://github.com/routsy/plugin-ads) | Advertisement manager plugin |

---

## Why Routsy?

| | Laravel | Routsy |
|---|---|---|
| Composer dependencies | ~70 packages | **0 packages** |
| WebSocket server | Pusher (paid) / Reverb | **Native PHP server** |
| Cache drivers | File, Redis, Memcached, DynamoDB | File, Redis, Memcached, Memory |
| NoSQL support | MongoDB via package | **Native** — JSON files, SQLite JSON1, MongoDB |
| PWA support | Package needed | **Built-in** — manifest, service worker, offline |
| Admin panel | Nova (paid) / Filament | **Built-in** — users, logs, plugins, free forever |
| AI integration | Package needed | **Built-in** — OpenAI client, embeddings, prompts |
| Firewall / anti-DDoS | Package needed | **Built-in** — IP blocking, SQLi/XSS detection |
| Plugin system | Package-based | **Built-in** — with GitHub installer, hooks, lifecycle |
| SSL management | External tools | **Built-in** — cert generation, verification, HSTS |

---

<p align="center">
  Built with ❤️ in Portugal · <a href="https://github.com/routsy">github.com/routsy</a>
</p>
