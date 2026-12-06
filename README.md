# PadhloJi Servers: Cloudflare Worker

Visitors must pass a Turnstile CAPTCHA before they can see any server link or status.
Uptime monitors, scrapers and bots only ever see the "Quick check" screen.

```
public/index.html   the page (the Worker injects your Turnstile site key)
public/logo.png     logo
src/index.js        Worker: Turnstile check, session cookie, live status
src/links.txt       YOUR LINKS (private, only the Worker can read this)
wrangler.jsonc      config
```

## 1. Create the Turnstile widget (2 min)

1. Cloudflare dashboard → **Turnstile** → **Add widget**
2. Hostname: your Worker's hostname (e.g. `padhloji-servers.<you>.workers.dev`, plus your custom domain if you use one)
3. Widget mode: **Managed**
4. Copy the **Site key** and the **Secret key**

## 2. Configure and deploy

```bash
npm install
```

1. In `wrangler.jsonc`, replace the `TURNSTILE_SITE_KEY` value with your real Site key.
2. Set the two secrets (paste the value when asked):

```bash
npx wrangler secret put TURNSTILE_SECRET   # the Turnstile Secret key
npx wrangler secret put SESSION_SECRET     # any long random string, e.g. output of: openssl rand -hex 32
```

3. Deploy:

```bash
npx wrangler deploy
```

## 3. Dashboard settings (do these once)

DDoS protection (L3/L4/L7) is already on automatically for everything on Cloudflare. Add these on top:

- **Security → Bots → Bot Fight Mode: On.** Challenges known bad bots automatically.
- **Security → WAF → Rate limiting rules:** add a rule for path `/api/verify`, e.g. 10 requests per 1 minute per IP, action **Block**. This stops people hammering the CAPTCHA endpoint.
- **Security → Settings → Security level:** Medium or High. Use **I'm Under Attack** only during an active attack.
- Custom domain (optional): **Workers & Pages → your Worker → Settings → Domains & Routes**.

Note: Bot Fight Mode and WAF rate limiting apply to domains on your Cloudflare account. On a bare `*.workers.dev` address you only get Turnstile plus the automatic DDoS protection. A custom domain unlocks the rest.

## Adding or changing servers

Edit `src/links.txt` and run `npx wrangler deploy` again.

```
# plain URL -> auto-named "Server 1", "Server 2"...
padhloji.netlify.app
# or choose a name
Backup | example.com
```

## What each layer does

| Layer | Stops |
|---|---|
| Turnstile (checked server-side) | Bots, scrapers, uptime monitors |
| Links only sent after verification | Link harvesting from page source |
| Signed HttpOnly session cookie, 30 min | Re-solving the CAPTCHA on every refresh, forged access |
| Origin / same-origin checks on `/api/*` | Simple scripts and cross-site abuse |
| Cloudflare DDoS + Bot Fight + rate limit | Floods and automated hammering |

Honest limits: no CAPTCHA is 100% bot-proof (paid human CAPTCHA-solving farms exist), and anyone who passes the check can still see the links. Turnstile plus rate limiting stops the realistic cases: monitors, crawlers and casual bots.

## Local testing

`.dev.vars` already holds Cloudflare's official always-pass **test** keys:

```bash
npx wrangler dev
```
