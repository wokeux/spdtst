# spdtst

Dark, lightweight **internet speed test** with **CS2 / FACEIT region latency**.

- Download / upload (Cloudflare edge)
- Latency, jitter, packet loss
- Bufferbloat score + live latency graph
- Valve CS2 SDR regions + FACEIT EU/CIS probes
- Fully **client-side** — no tracking, no accounts, no backend required

## Run locally

```bash
# serve the static site
python3 -m http.server 8080 --directory www
# open http://localhost:8080
```

Or:

```bash
npm start
```

## Deploy (Vercel)

```bash
npm run build
```

`vercel.json` points `outputDirectory` at `dist` (copy of `www/`). Connect the repo in Vercel and deploy.

## Privacy

All measurements run in your browser against public endpoints (Cloudflare Speed, Steam SDR / AWS DynamoDB HEAD probes used for latency). No analytics or personal data is collected by this project.

## License

MIT
