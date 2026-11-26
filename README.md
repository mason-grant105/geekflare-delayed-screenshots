# Geekflare Delayed Screenshots: Best Way to Capture Rendered Pages After JavaScript Execution — How to Avoid Timeouts Actually and Get Consistent Images for CI Pipelines Across Multiple Environments Without Manual Tweaks

Welcome, backend engineers. If you have ever wrestled with headless-Chrome timeouts, anti-bot challenges, or surprise credit bills while building a service that depends on delayed-render screenshots, this guide is for you. It walks through the **Geekflare Screenshot API**—the only service that bundles real-browser rendering, JavaScript execution, ad-blocking, CAPTCHA bypass, geo-proxy and AI-vision flags under a single credit-based model—while staying honest about pricing, limits and real-world trade-offs. You will find a concise competitor snapshot, a deep dive into credit math, copy-paste ready code, and a clear recommendation for teams of any size. No fluff, no hidden fees, just the facts you need to keep your engineering budget predictable.  

---  

## Comparing Geekflare With the Rest of the Field

| Vendor | Core Strength | Main Trade-off | Pricing |
|--------|---------------|----------------|---------|
| **Geekflare** | Unified real-browser rendering, built-in anti-bot, AI-vision flags, 99.9% uptime, shared credit pool across fourteen APIs | Proxy add-on consumes extra credits, no direct bucket upload | <https://geekflare.com/pricing/> |
| Microlink | Rich OpenGraph metadata and link-preview generation alongside captures | Screenshots are secondary to metadata features | <https://microlink.io/#pricing> |
| Site-Shot | Simple API with a basic web UI | Limited rendering customization, no AI or no-code integrations | <https://www.site-shot.com/pricing/> |
| ScreenshotAPI.net | Straightforward REST parameters for lightweight captures | Smaller geo-proxy footprint, no AI-vision tooling | <https://screenshotapi.net/pricing> |
| ApiFlash | AWS Lambda + Chrome infrastructure with CDN caching and free sandbox | Lacks built-in compliance timestamps and AI-vision link highlighting | <https://apiflash.com/pricing> |

**Takeaway:** Geekflare is the only provider that bundles a full suite of anti-bot, compliance and AI-vision features under a single credit system. Competitors may appear cheaper at first glance, but they either lack geo-proxy, require separate services for CAPTCHA bypass, or force you to stitch together multiple tools. When your workload needs reliable delayed rendering with legal-grade timestamps, Geekflare remains the most cost-effective choice once you factor in the credit multiplier.  

---  

## How Credit Multipliers Quietly Inflate Your Monthly Invoice

Geekflare's credit model is transparent: every API call consumes a fixed number of credits, and you purchase credits in bulk via a subscription tier or a one-time pack. Credits **reset each month** and never carry over, so you can predict your ceiling precisely.  

| Capture Type | Credits per Call | Free-Tier Capacity (captures) | Starter Cost per 1,000 captures | Growth Cost per 1,000 captures | Business Cost per 1,000 captures |
|--------------|------------------|------------------------------|--------------------------------|-------------------------------|----------------------------------|
| Standard screenshot (real-browser, JS, ad-block, CAPTCHA bypass) | 5 | ~100 | USD 9.50 | USD 3.45 | USD 1.75 |
| Proxy-enhanced screenshot (adds geo-proxy) | 9 | N/A (Free tier has no proxy) | USD 17.10 | USD 6.21 | USD 3.14 |

### Scenario 1 – 20,000 standard captures per month

*Growth tier provides 100,000 credits → 20,000 × 5 = 100,000 credits, fully covered.* No extra credit packs are needed.  

**Scenario 2 – 5,000 proxy captures per month**

*Each proxy capture costs 9 credits → 5,000 × 9 = 45,000 credits.* Growth tier (100,000 credits) still covers it, leaving 55,000 credits for other jobs.  

**Scenario 3 – Burst beyond plan limits**

If you reach 100 percent of your monthly credit allowance, requests pause until you either upgrade or add a one-time pack. A **Blaze pack** adds 50,000 credits for USD 50, instantly extending capacity without changing the plan tier. Because the credit cost per capture stays constant, the effective dollar cost per 1,000 captures drops only when you buy larger packs (for example Blaze or Supernova) that bring the per-credit price close to USD 1.00 per 1,000 credits.  

The key point is that **credit multipliers are linear**: a proxy capture always costs 9 credits, regardless of plan size. This makes budgeting straightforward—just multiply your expected capture count by the credit cost, compare it to your tier's credit allowance, and decide if a pack is needed.  

---  

## What You Actually Get Inside Geekflare's API Suite

**Core Screenshot Endpoint**

* **URL:** `POST https://api.geekflare.com/screenshot`  
* **Auth:** `x-api-key` header with the shared key used for all fourteen Geekflare APIs.  

**Mandatory Rendering Controls**

| Parameter | Default | Range / Options | Description |
|-----------|---------|----------------|-------------|
| `url` | — | Any publicly reachable URL (e.g., `https://developer.mozilla.org/en-US/docs/Web/HTTP`) | Target page to capture |
| `fullPage` | `true` | Boolean | Captures the entire scrollable height |
| `viewportWidth` | `1280` | 320 – 3840 px | Emulates device screen width |
| `viewportHeight` | `720` | 240 – 2160 px | Emulates device screen height |
| `device` | `desktop` | `desktop` / `mobile` | Chooses a user-agent string |
| `scaleFactor` | `1` | 1 – 5 | HiDPI/Retina rendering |
| `theme` | `auto` | `light` / `dark` / `auto` | Matches CSS `prefers-color-scheme` |
| `delay` | `0` | 0 – 10 s | Waits before snapshot (critical for delayed render) |
| `disableAnimations` | `false` | Boolean | Stops CSS animations for a stable frame |
| `removeBackground` | `false` | Boolean | Produces a transparent PNG if set |
| `format` | `png` | `png` / `jpeg` / `webp` | Output image format |
| `quality` | `80` | 10 – 100 (for JPEG/WebP) | Compression level |
| `selector` | — | CSS selector string | Capture only a DOM fragment |
| `fallbackToFullPage` | `true` | Boolean | If selector fails, capture full page |
| `addTimestamp` | `true` | Boolean | Watermarks a UTC timestamp for audit trails |
| `highlightLinks` | `true` | Boolean | Draws bounding boxes around interactive elements (AI-vision friendly) |
| `inline` | `false` | Boolean | Returns Base64 data URI instead of a CDN URL |
| `proxyCountry` | — | ISO-3166-1 alpha-2 (194 countries) | Enables geo-proxy (adds +4 credits on paid plans) |
| `blockAds` | `true` | Boolean | Blocks common ad networks |
| `hideCookie` | `true` | Boolean | Hides cookie-banner overlays |
| `skipCaptcha` | `true` | Boolean | Bypasses most visual CAPTCHAs |

A standard call (no proxy) consumes **5 credits**. Adding `proxyCountry` bumps the cost to **9 credits** because the proxy add-on consumes an extra 4 credits, which are only available on paid tiers.  

**Output**

* **Default:** A CDN URL that lives for 30 days.  
* **Inline mode:** Base64 data URI embedded directly in the JSON response, handy for server-less pipelines that avoid a secondary fetch.  

**Rate Limits**

| Tier | Requests per second |
|------|----------------------|
| Free | 1 |
| Starter | 5 |
| Growth | 10 |
| Business | 25 |
| Enterprise | up to 1,000 (custom) |

Exceeding the limit returns a `429 Too Many Requests` error; the request does **not** consume credits.  

**Reliability Guarantees**

* **Uptime:** 99.9% across Google Cloud Platform and Cloudflare (see the About page).  
* **Failed renders (5xx):** Free of charge, credits are not deducted.  
* **Usage alerts:** Email at ninety percent consumption, automatic pause at one hundred percent.  

**Ecosystem**

Geekflare ships SDKs for Python (`geekflare-api`) and Node/TypeScript (`@geekflare/api-node`), plus cURL examples for any language. The **Managed Cloud Platform (MCP)** at <https://mcp.geekflare.com/mcp> exposes eighteen tools, including `screenshot`, `url2pdf` and `webScrape`. AI-vision integrations are ready via LangChain, LlamaIndex and the Vercel AI SDK. No-code platforms such as n8n, Zapier, Make and Google Sheets have first-class nodes, letting you schedule delayed renders without writing a line of code.  

---  

## Working Code: Calling Geekflare in Minutes

### Python SDK Example (delayed render, geo-proxy, inline output)

```python
from geekflare_api import GeekflareClient

# Initialise client with your shared API key
client = GeekflareClient(api_key="YOUR_API_KEY")

# Target a page that loads content after a five-second JavaScript delay
payload = {
    "url": "https://developer.mozilla.org/en-US/docs/Web/HTTP",
    "fullPage": True,
    "viewportWidth": 1440,
    "viewportHeight": 900,
    "device": "desktop",
    "delay": 5,                     # wait for delayed render
    "proxyCountry": "DE",           # geo-proxy to Germany (adds +4 credits)
    "inline": True,                 # get Base64 data URI back
    "addTimestamp": True,
    "highlightLinks": True,
    "format": "png"
}

response = client.screenshot(payload)
print("Base64 image length:", len(response["image"]))
# The call consumed 9 credits (standard 5 + proxy 4)
```  

### cURL Example (quick test from the terminal)

```bash
curl -X POST https://api.geekflare.com/screenshot \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
        "url": "https://developer.mozilla.org/en-US/docs/Web/HTTP",
        "fullPage": true,
        "viewportWidth": 1280,
        "viewportHeight": 720,
        "device": "desktop",
        "delay": 3,
        "proxyCountry": "JP",
        "format": "jpeg",
        "quality": 85,
        "addTimestamp": true,
        "highlightLinks": true
      }'
```  

Both snippets hit the same endpoint, respect the delayed-render `delay` parameter, and (if you are on a paid tier) will charge **9 credits** per request because of the `proxyCountry` field.  

---  

## Annual vs Monthly Billing — Plus One-Time Credit Packs

Geekflare offers two billing rhythms:  

| Plan | Monthly Price (USD) | Yearly Price (USD, two months free) |
|------|---------------------|--------------------------------------|
| Free | 0 | — |
| Starter | 19 | 19 (no discount) |
| Growth | 69 | 58 (billed yearly) |
| Business | 349 | 349 (no discount) |
| Enterprise | Custom | Custom |

Switching to annual billing on the Growth tier drops the per-month cost from **69 USD** to **58 USD**—a clean two-month-free benefit. The per-credit rate stays at USD 0.00069, so you still receive the same credit volume (100,000) for less cash outlay.  

**Credit Packs (stackable, one-year validity)**

| Pack | Price (USD) | Credits | Approximate cost per 1,000 credits |
|------|-------------|---------|------------------------------------|
| Spark | 10 | 5,000 | 2.00 |
| Blaze | 50 | 50,000 | 1.00 |
| Inferno | 100 | 100,000 | 1.00 |
| Supernova | 200 | 200,000 | 1.00 |

You can buy a pack even on the Free tier; the credits simply add to whatever monthly allowance you have. Because packs never expire within a year, they are perfect for occasional spikes—e.g., a marketing campaign that needs 30,000 extra screenshots in a single month. Purchase a **Blaze** pack and you instantly gain 50,000 extra credits without changing your subscription.  

**Refund Policy**

Geekflare backs every plan with a seven-day money-back guarantee if you consume less than ten percent of your allocated credits. Cancel anytime; there are no termination fees. This safety net is especially useful when you are piloting a new delayed-render workflow and want to validate cost before committing.  

---  

## Geekflare Subscription Lineup and Rate-Limit Caps

| Tier | Price / Billing | Monthly Credits | Requests / s | Team Seats | Log Retention | Proxy Access |
|------|-----------------|----------------|--------------|------------|---------------|--------------|
| **Free** | 0 | 500 | 1 | 1 | 7 days | No |
| **Starter** | 19 USD/mo | 10,000 | 5 | 3 | 30 days | +4 credits (paid only) |
| **Growth** | 69 USD/mo **or** 58 USD/mo billed yearly | 100,000 | 10 | 5 | 30 days | +4 credits |
| **Business** | 349 USD/mo | 1,000,000 | 25 | 25 | 90 days | +4 credits |
| **Enterprise** | Custom | Custom | up to 1,000 (custom) | Custom | Custom | +4 credits |

**Important operational notes**  

* **No credit rollover:** Unused credits vanish on the first of the next billing cycle.  
* **Ninety-percent usage alert:** Geekflare emails you when you cross the ninety-percent threshold, giving you time to add a pack or upgrade.  
* **One-hundred-percent pause:** Requests stop automatically once you hit the credit ceiling; you must act to resume.  
* **Failed 5xx requests:** Free of charge, keeping your credit balance intact.  

These rules make the credit model predictable. You never receive surprise overage charges; you simply stop receiving screenshots until you add more credits.  

---  

## A Fair Verdict on Strengths, Limitations, and Best-Fit Teams

**Strengths**

* **Unified anti-bot stack** (ad blocking, cookie-banner hiding, CAPTCHA bypass) baked into every screenshot for a flat five-credit price.  
* **Delayed-render support** via the `delay` parameter, letting you capture SPAs that load content after network idle.  
* **Compliance-ready timestamps** and **AI-vision link highlighting** out of the box, which many competitors lack.  
* **Predictable credit pricing** and a generous free tier for low-volume testing.  
* **Robust ecosystem**: SDKs, MCP, LangChain/LlamaIndex integrations, and first-class no-code nodes.  
* **Ninety-nine-point-nine percent uptime** backed by GCP and Cloudflare, with free retries on server errors.  

**Limitations**

* **No direct bucket upload** (S3/GCS) – you must pull the CDN URL or Base64 data and store it yourself.  
* **Proxy add-on consumes extra credits** and is unavailable on the Free tier, so truly global coverage requires a paid plan.  
* **No GPU-accelerated tier**; rendering speed is bounded by the shared Chrome pool.  
* **No built-in recurring scheduler** – you need external cron, CI or a no-code automation platform to trigger periodic captures.  

**Best-Fit Teams**

| Use-case | Recommended Tier | Reason |
|----------|------------------|--------|
| Startup prototyping (< 5,000 screenshots / mo) | Free or Starter | Free tier covers early experiments; Starter adds proxy for regional testing. |
| SaaS product with nightly report screenshots (≈ 30,000 / mo) | Growth (monthly or yearly) | 100,000 credits comfortably cover both standard and occasional proxy captures; yearly billing saves two months. |
| Enterprise analytics platform (> 500,000 / mo) | Business or Enterprise | High credit volume and twenty-five requests / s (or custom up to one thousand) prevent throttling during bulk backfills. |
| Marketing agency needing occasional spikes | Any tier + Blaze/Inferno pack | Packs let you burst without upgrading the whole subscription. |

In short, if your pipeline demands reliable delayed rendering, anti-bot robustness and transparent credit accounting, Geekflare is the honest choice. Its limitations are clear, its uptime is solid, and its pricing scales linearly with usage—exactly what a pragmatic backend team needs.  

---
