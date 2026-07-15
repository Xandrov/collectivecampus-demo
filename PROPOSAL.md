# Upwork proposal — Collective Campus

*Paste-ready. Trim the middle if you want it shorter; the first three lines are what earn the read.*

---

Hi — I read your post and did the discovery phase before writing this.

I crawled collectivecampus.io this morning. You mentioned three issues: the placeholder headline, the broken "Featured In" logos, and the "Link 1/2/3" nav items. I found fourteen. A few you'll want to know about today:

- **There's a typo live inside an `<h1>` on your homepage: "OIUR MISSION."**
- **"Contact us" is a dead link (`href="#"`) in both your nav and your footer.** The `/contact` page works fine — the two most-clicked paths to it don't reach it. On a site whose job is inbound leads, that's the one I'd fix this week.
- **Your "Featured In" links aren't randomly broken — they're a paste artifact.** Three of the seven (news.com.au, Yahoo Finance, NZ Herald) have hrefs containing `](` and the URL twice. Someone pasted markdown-formatted links into Webflow's href field. Four work; three don't.
- **You have zero structured data.** Not one JSON-LD block on the site. Given you're being cited in ChatGPT and Perplexity *already*, this is the biggest upside available to you — you're ranking there despite the markup, not because of it.
- Also: three `<h1>`s on the homepage, 44 of 44 images with empty alt text, ~11 typefaces loading, `Web3 Strategy` and `Public Sector Innovation` both pointing at the wrong pages, and two different phone numbers between your nav and footer.

I built a working prototype rather than describing one — homepage, a service page rebuilt at its existing URL, and the full audit:

**[link]**

Three things I'd point you to:

**1. The positioning.** You said you have one foot in "corporate innovation" and one in "AI automation." I don't think you bury either. The line the homepage hangs on is: *for over a decade, we've taught organisations how to change — AI is what changed.* Ten years of accelerators and training for Charter Hall, MetLife and Sportsbet isn't legacy baggage, it's the credibility for the AI offer. The IA puts both pillars side by side.

**2. Every URL in that proposed nav already exists on your site.** The restructure needs zero redirects. That's the point — the safest migration is the one that doesn't move anything that's working.

**3. On not losing traffic.** Baseline first: full crawl, GSC top-pages export, and AI-citation spot-checks in ChatGPT/Perplexity *before* anything changes. You can't prove you didn't lose traffic without a pre-change baseline, and most redesign post-mortems fail right there. Then: preserve URLs by default, 1:1 301s with no chains where something must move, protect titles/H1s/copy on the high performers, stage on a subdomain under `noindex`, verify on launch day, monitor for 30.

On AI search — it rewards different things than link equity does. LLM crawlers want explicit, extractable, well-structured facts: schema, clean heading hierarchy, self-contained answers, consistent NAP. Every page in that prototype ships real JSON-LD (Organization, Service, FAQPage, BreadcrumbList). View source and you'll see it.

Everything in the prototype is your real copy, your real testimonials, your real URLs. I invented no metrics and no outcomes. The handful of things I couldn't verify — which phone number is primary, your official social URLs — are flagged as comments in the HTML rather than guessed at.

Happy to start with the paid discovery/audit as you scoped it. The fourteen findings are already documented; the rest is the GSC baseline, the top-pages-by-traffic pass, and agreeing the "handle with care" list before any design starts.

— Mukul, Xandrov Labs

---

## Notes before you send

- **Replace `[link]`** with wherever you host the prototype.
- **Portfolio:** the post asks for 2–3 live Webflow B2B redesigns. Add yours — this prototype demonstrates the thinking, but they explicitly asked for shipped work.
- **Availability/timeline:** the post asks for both and I've left them out deliberately — your call to make, not mine to invent.
- **Tone check:** this leads with their bugs. That's the whole wedge, but it is blunt — soften the opening if you'd rather.
