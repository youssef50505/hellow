# دليل مشاريع Java - ثلاث تاسكات كاملة

[![CI](https://github.com/youssef50505/hellow/actions/workflows/ci.yml/badge.svg)](https://github.com/youssef50505/hellow/actions/workflows/ci.yml)

صفحة واحدة (HTML + CSS) بتشرح ثلاث مشاريع Java من الصفر لحد ما تعمل Run، بالعامية المصرية وبتصميم عربي RTL.

## المشاريع اللي في الدليل

1. **نظام إدارة المكتبة (Library Management)** - الكتب والأعضاء والاستعارة.
2. **نظام التجارة الإلكترونية (E-Commerce)** - المنتجات والسلة والطلبات.
3. **نظام السمارت هوم (Smart Home)** - الأجهزة والتشغيل والحالات.

## اللي جوه الصفحة

- خطوة صفر: تجهيز بيئة العمل قبل ما تبدأ تكتب كود.
- لكل مشروع: الكود بالشرح سطر بسطر وطريقة التشغيل.
- زرار تبديل بين الوضع الفاتح والغامق.

## لقطات الشاشة (Screenshots)

<img src="docs/screenshots/home.png" alt="الصفحة الرئيسية للدليل على الديسكتوب: العنوان، وكارت الخطوة 0، وأول خطوة في تجهيز بيئة العمل" width="860">

*على الديسكتوب بعرض 1350 بكسل: العنوان، وكارت الخطوة صفر بشريطه الأخضر، وأول خطوة في التجهيز.*

<img src="docs/screenshots/mobile.png" alt="نفس الصفحة على موبايل بعرض 390 بكسل: القائمة فوق، والعنوان، وكارت الخطوة 0" width="300">

*على الموبايل بعرض 390 بكسل: القائمة بتتلف على تلات سطور، والعنوان والكارت زي ما هما.*

## التشغيل

افتح `index.html` في المتصفح مباشرة، أو شغّل سيرفر محلي من فولدر المشروع:

```bash
python -m http.server
```

بعدها افتح `http://localhost:8000`.

## الملفات

- `index.html` - الدليل كامل.
- `style.css` - التنسيق والوضع الفاتح والغامق.

مترخّص MIT، © 2026 Youssef Hassan. شوف `LICENSE`.

## Production build and deploy

Everything below was run on this commit.

```bash
npm ci            # no dependencies, this only writes the lockfile check
npm run lint      # syntax check every script
npm run build     # publish gates, then dist/
npm test          # 6 checks against the build and the running server
PORT=8080 npm start
```

`npm run build` refuses to publish a page that uses a pictographic character, loads anything from a third party, or points at a file that is not in the tree. It strips HTML comments, stamps the commit into a `build` meta tag and prints the before/after size of every file. It writes `dist/`.

The server reads two variables, listed by name in `.env.example`:

| Variable | Default | Meaning |
| --- | --- | --- |
| `PORT` | `8080` | port to listen on |
| `HOST` | `0.0.0.0` | interface to bind; `127.0.0.1` on a laptop |

Run proof:

```bash
curl -fsS http://localhost:8080/healthz        # {"status":"ok","version":"1.1.0",...}
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/   # 200
```

`/healthz` is what a load balancer or a container health check should watch. Every response carries `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer` and a strict Content-Security-Policy. Text is gzipped, pages are revalidated by ETag, and a path that climbs out of `dist/` is refused.

Container (base image pinned by tag):

```bash
docker build -t hellow:1.1.0 .
docker run --rm -p 8080:8080 hellow:1.1.0
curl -fsS http://localhost:8080/healthz
```

Any static host also works: publish `dist/`.

## Changelog

### 1.1.0

- Added a production build (`npm run build`) with three publish gates, a `dist/` artifact, a commit stamp and a size report.
- Added a zero-dependency server with `PORT`/`HOST`, gzip, ETag, security headers and `/healthz`, a multi-stage `Dockerfile` with a `HEALTHCHECK`, `.env.example`, and a CI workflow that builds, tests, serves the build and builds the image on Node 20 and 22.
- Added six tests: the build output and the running server.
- Removed every pictographic character from the interface.
- Replaced the coffee, sun and moon characters in the header and the theme button with plain text, and the check mark on the copy button with the words alone.
