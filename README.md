# Collective Campus — Redesign Prototype

A working prototype renovation of [collectivecampus.io](https://collectivecampus.io), built by [Xandrov Labs](https://xandrov.com) as part of an Upwork proposal.

This is **not a rebrand.** It's a careful renovation of a site that already ranks, already gets cited in AI search, and already converts — built to prove we understand what's load-bearing before we touch it.

## The three pages

| File | What it is |
|---|---|
| `index.html` | The renovated **homepage** — real copy, real URLs, reconciled positioning |
| `audit.html` | **"What we found before you hired us"** — the 14 defects we found in your live DOM |
| `ai-strategy.html` | The **Process Audit & AI Strategy** service page, rebuilt at its existing URL, plus the proposed IA and an FAQ block with real schema |

**View it:** open `index.html` in any browser. No build step, no dependencies. Each page is a single self-contained HTML file; the only external request is Google Fonts.

## What we found before writing a word of proposal

Your brief mentioned three issues. We crawled the live site on **15 July 2026** and documented **fourteen**. The full evidence is in `audit.html`; the headlines:

**You told us about:**
1. A leftover Webflow/Flowbase template navbar in production — two `Link 1 / Link 2 / Link 3` dropdowns plus `Pricing` and `Sign In`, all resolving to `#` (CSS classes `nav-link-n7`, `button-n7`; `flowbase.png` still loading)
2. Broken "Featured In" links
3. Placeholder nav items

**We also found:**
4. **A typo live inside an `<h1>`: "OIUR MISSION"**
5. The Featured In links are broken because of a **markdown paste artifact** — three hrefs (news.com.au, Yahoo Finance, NZ Herald) contain `](` and the URL twice. Someone pasted `[text](url)` into Webflow's href field. 4 of 7 work; 3 don't.
6. **"Contact us" is a dead link (`#`) in both the nav and the footer** — your primary conversion path doesn't reach `/contact`
7. Two nav items point at the wrong pages — `Web3 Strategy` → AI Strategy's URL, `Public Sector Innovation` → Legal Academy's URL
8. **Three `<h1>`s on the homepage** — "Unlock Efficiency…", "OIUR MISSION", "CASE STUDIES"
9. **Zero structured data** — not a single JSON-LD block on the site
10. **44 of 44 images have empty `alt`**
11. ~11 typefaces loading on one page
12. Body copy is Arial at 14px
13. Duplicate case-study card; two different phone numbers (`1800 577 346` vs `+61 433 261 580`); "Remote working COVID-19" still in the nav
14. The positioning split: the homepage is all AI automation, the nav is all corporate innovation

## The positioning answer

You said you have "one foot in each." Our recommendation is not to bury either one:

> **For over a decade, we've taught organisations how to change. AI is what changed.**

Ten years of accelerators, hackathons and capability training for Charter Hall, MetLife and Sportsbet isn't legacy baggage — it's the *credibility* for the AI offer. The IA puts **AI & Automation** and **Innovation & Training** side by side as two co-equal pillars under one promise.

**Every URL in the proposed navigation already exists on your site — so the restructure needs zero redirects.**

## On not losing your traffic

The full plan is in `audit.html`. The short version: baseline first (you cannot prove you didn't lose traffic without a pre-change baseline), preserve URLs by default, 1:1 301s with no chains where a URL must move, protect titles/H1s/copy on high performers, stage on a subdomain under `noindex`, then verify and monitor for 30 days.

On AI search specifically: LLM crawlers reward explicit, extractable, well-structured facts — schema, clean heading hierarchy, self-contained answers, consistent NAP — over link equity. A page with three H1s, zero JSON-LD and 44 empty alts is hard for a model to cite with confidence. Every page here ships real JSON-LD (`Organization`, `WebSite`, `ItemList`, `Service`, `FAQPage`, `BreadcrumbList`, `Article`) — view source and you'll see it.

## What's real and what isn't

Every word of copy, every testimonial, every client name, every URL and every press link is **taken from your live site**. We invented no metrics, no client counts, no outcomes, no awards.

Open items flagged in the HTML as comments, for you to confirm:

- **Which phone number is primary** — the nav says `1800 577 346`, the footer says `+61 433 261 580`. We used the 1800 number throughout.
- **`sameAs` social URLs** in the Organization schema are illustrative — we didn't want to guess your official profiles.
- **Service naming** — the homepage card says "Process Automation", the nav says "Workflow Automation". We mirrored your live split rather than silently picking one.
- **Timeline ranges** on the audit page are illustrative pending scope.
- The ebook cover is a CSS-drawn stand-in.

---

*Prototype prepared by [Xandrov Labs](https://xandrov.com). Not affiliated with or authorised by Collective Campus — built for proposal purposes.*
