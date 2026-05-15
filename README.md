[README.md](https://github.com/user-attachments/files/27800765/README.md)[Uploadin# ScribeFlow AI — Launch Guide

## Your 3 files
```
scribeflow/
├── index.html          ← the full app + landing page
├── api/generate.js     ← serverless function (keeps API key secret)
└── vercel.json         ← routing config
```

---

## STEP 1 — Deploy to Vercel (15 min)

1. Go to github.com → New repository → name it `scribeflow`
2. Upload these 3 files (drag & drop)
3. Go to vercel.com → Sign up free → "Add New Project"
4. Import your GitHub repo → click Deploy
5. In Vercel dashboard → Settings → Environment Variables → add:
   ```
   ANTHROPIC_API_KEY = sk-ant-your-key-here
   ```
6. Get your Anthropic API key at: console.anthropic.com
7. Redeploy → your app is live at `scribeflow.vercel.app`
8. Optional: buy `scribeflow.ai` or `getscribeflow.com` on Namecheap (~$12/yr)

---

## STEP 2 — Set up Stripe (20 min, zero code)

1. Go to stripe.com → create account → verify email
2. Dashboard → Products → "Add product"
   - Create "Starter Plan" → $49/month (recurring)
   - Create "Pro Plan" → $99/month (recurring) → add 7-day free trial
3. Dashboard → Payment Links → "Create link" for each plan
4. Copy the links and paste them into index.html replacing:
   - `YOUR_STRIPE_STARTER_LINK`
   - `YOUR_STRIPE_PRO_LINK`
5. Push to GitHub → Vercel auto-deploys

That's it. Stripe handles: payments, invoices, receipts, failed card retries, VAT/tax (with Stripe Tax), and the customer portal.

---

## STEP 3 — Where to post on launch day

### Free (do all of these — same day)
- **ProductHunt**: producthunt.com/posts/new — post at 12:01am PT Tuesday
- **IndieHackers**: indiehackers.com → "Share a project"
- **Reddit r/entrepreneur**: "I built an AI content tool for e-commerce — feedback?"
- **Reddit r/shopify**: lead with the problem, not your product
- **Facebook Group — Shopify Entrepreneurs** (100k+ members): post a demo video
- **Facebook Group — WooCommerce Help**: same
- **X/Twitter**: thread — "I built X in Y days, here's what I learned" with demo GIF
- **LinkedIn**: founder story post with before/after content example

### Paid (start week 2 after validating)
- **Meta Ads**: target "Shopify" + "small business owner" + 28-45 + US/CA/AU
  - Budget: $20/day → expect ~$15-25 cost per trial signup
  - Creative: 30-sec demo video works best
- **Google Ads**: "ai content generator for shopify", "product description writer"

---

## Revenue math
- 20 Pro subscribers × $99 = $1,980/month = $495/week
- API cost per customer: ~$2-4/month (very generous usage)
- Hosting: $0 (Vercel free tier handles it easily)
- **Net margin: ~96%**

---

## Your only decisions (everything else runs itself)
1. Pricing strategy (add annual plan? agency tier?)
2. Which niche to focus on (e-commerce? service businesses? agencies?)
3. Which growth channel to invest in (SEO, paid, partnerships?)
g README.md…]()
