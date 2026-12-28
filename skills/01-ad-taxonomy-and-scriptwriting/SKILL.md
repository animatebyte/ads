---
name: ad-taxonomy-and-scriptwriting
description: >
  Phase 01 of ads-producer. Defines the complete 20-category taxonomy of
  Emotional-First Ads (10 categories) and Purchase-First Direct Response Ads
  (10 categories), plus Hybrid Phased-Scope architectures (e.g., 0-15s Emotional
  Scope -> 15-30s Buying-Behavior Injection). Maps Eugene Schwartz's 5 Stages
  of Awareness and Google's ABCD framework into timed ad_script.md,
  beat_sheet.json, and 3 split-test Hook Variants (A/B/C).
---

# Ad Taxonomy & Scriptwriting (`01-ad-taxonomy-and-scriptwriting`)

Every high-converting video ad starts by choosing the right **strategic category**, matching the buyer's **awareness stage**, and locking a **timed beat architecture** where every second has a single job.

## Inputs → Outputs
- **Input:** `00_verification/ad_brief.md`, `project.json`.
- **Output inside `production/<campaign>/studio/01_script/`:**
  1. `category_choice.md` — Selected Emotional / Purchase-First / Hybrid category + awareness-stage rationale.
  2. `ad_script.md` — Two-column A/V script (Timestamp | Scope | Visual & On-Screen Text | Spoken VO & SFX).
  3. `beat_sheet.json` — Structured second-by-second beats with `scope`, `intensity_1_to_10`, and `abcd_pillar`.
  4. `hook_variants.md` — 3 distinct `0–3s` opening hooks (Hook A: Emotional/Pain, Hook B: Pattern Interrupt/Curiosity, Hook C: Direct Outcome/Proof) for A/B testing.

---

## Complete Ad Taxonomy (20 Categories)

### Part A: Emotional-First Ad Categories (10 Categories)
*Primary goal: Bypass System 2 skepticism, trigger System 1 emotional resonance, build mental availability, and make the viewer **feel** before they evaluate.*

| # | Category | Core Psychological Lever | Best For | Signature Visual & Narrative Beat |
|---|---|---|---|---|
| **E01** | **Identity & Aspiration** | Self-image transformation (*"Who I become"*) | Apparel, fitness, luxury, productivity, courses | Ordinary moment → elevated future-self mirror |
| **E02** | **Empathy & Relatable Pain / Relief** | Deep recognition (*"You see my exact struggle"*) | Skincare, SaaS, health, parenting, home | Unfiltered daily frustration → visceral sigh of relief |
| **E03** | **Humor, Absurdity & Pattern Interrupt** | Laughter drops cognitive defenses (+talkability) | Consumer goods, apps, snacks, fintech | Deadpan exaggeration of the problem → witty product save |
| **E04** | **Nostalgia & Heritage** | Warm memory association & earned trust | Food/bev, family brands, craft goods | Sensory throwback cue → timeless present-day ritual |
| **E05** | **Social Belonging & Tribal Unity** | In-group identity (*"People like us use this"*) | Communities, creator brands, sports, gaming | Shared insider language, collective ritual, belonging |
| **E06** | **Pride, Triumph & Underdog Overcoming** | Vicarious victory & perseverance | Athletics, education, B2B tools, career | Quiet grind + setback → decisive breakthrough moment |
| **E07** | **Awe, Craftsmanship & Sensory Desire** | Aesthetic elevation & tactile craving | Food, beauty, watches, hardware, travel | Macro slow-mo texture, precision craft, ASMR beauty |
| **E08** | **Purpose, Values & Mission-Driven** | Moral elevation (*"Buying this reflects my values"*) | Sustainability, ethical DTC, nonprofits | Real human/planet impact story → buyer as hero |
| **E09** | **Curiosity, Mystery & Tension-Release** | Open loop (Zeigarnik effect) → dopamine payoff | Tech launches, movies, innovative gadgets | Unexplained visual anomaly → satisfying mechanism reveal |
| **E10** | **Fear-of-Loss & Protective Care** | Loss aversion & caregiver instinct | Insurance, security, health, finance, backup | Vulnerable moment of what's at stake → calm protection |

### Part B: Purchase-First Ad Categories (10 Categories)
*Primary goal: Capture in-market demand and enforce immediate buying behavior through visual proof, mechanism clarity, social validation, value stacking, and frictionless CTAs.*

| # | Category | Core Conversion Mechanism | Best For | Signature Visual & Narrative Beat |
|---|---|---|---|---|
| **P01** | **Problem → Agitation → Solution (PAS) Demo** | Pain contrast → instant product resolution | DTC gadgets, SaaS, household, beauty | Frustrating failure → 3-second product fix |
| **P02** | **Visual Proof & Side-by-Side Comparison** | Undeniable optical contrast (*Us vs. Them*) | Cleaning, cookware, tools, software, apparel | Split-screen test with live timer / measurable result |
| **P03** | **UGC Testimonial & Authentic Peer Review** | Cialdini Social Proof + native feed trust | E-commerce, supplements, skincare, apps | Handheld selfie confession → real result → link |
| **P04** | **Founder / Expert Authority Breakdown** | Cialdini Authority + unique mechanism | Health, tech, B2B, engineered products | Lab/whiteboard/workshop reveal of *why* it works |
| **P05** | **Irresistible Offer, Bundle & Risk-Reversal** | Hormozi Value Equation + zero-risk guarantee | High-ticket, subscriptions, launches, promos | Value stack graphic + price anchor + 30/60-day guarantee |
| **P06** | **Unboxing, First-Impression & Sensory ASMR** | Endowment Effect (mental ownership simulation) | Physical DTC, electronics, gifting, cosmetics | Crisp box opening → tactile reveal → first use |
| **P07** | **3-Reasons-Why / Feature-to-Benefit Listicle** | Rapid cognitive ease + objection sweep | Multi-feature products, apps, travel gear | Numbered kinetic overlays (`1`, `2`, `3`) at fast cuts |
| **P08** | **Myth-Busting & Objection Crusher** | Pattern interrupt + cognitive reframe | Crowded markets, skeptical buyers | *"Stop buying X because..."* → superior mechanism |
| **P09** | **Scarcity, Drop & Seasonal Urgency** | Cialdini Scarcity + FOMO deadline | Flash sales, limited editions, Q4/Black Friday | Countdown / low-stock counter + rapid-fire highlights |
| **P10** | **Live Walkthrough, Before/After & ROI Proof** | Concrete measurable outcome + low effort | SaaS, AI tools, coaching, B2B, home | Screen/time-lapse showing exact before → after metric |

---

## Hybrid Phased-Scope Presets (Emotional Opening → Buying-Behavior Injection)

When `focus_mode = "hybrid"`, pair one **Emotional Category (`E01`–`E10`)** for the opening scope with one **Purchase-First Category (`P01`–`P10`)** for the conversion scope:

| Format | Emotional Scope Window | Bridge Pivot | Buying-Behavior Scope Window |
|---|---|---|---|
| **15s Short-Form Punch** | `0–5s` (33%) — Hook emotion/pain | `5–6s` — Mechanism reveal | `6–15s` (60%) — Visual proof + Loss/Social Proof + CTA |
| **30s Standard Hybrid** | `0–15s` (50%) — Full emotional micro-arc | `14–16s` — *"Until we built..."* pivot | `15–30s` (50%) — Proof + Cialdini + Value Stack + Guarantee + CTA |
| **45s–60s Story-to-Sale** | `0–20s` (35%) — Relatable human story | `20–23s` — Turning point + brand reveal | `23–60s` (60%) — Demo + Authority + Social Proof + Risk Reversal + CTA |

---

## Eugene Schwartz 5 Stages of Awareness Routing

- **Unaware / Problem-Aware:** Lead with **Emotional (`E01`–`E10`)** or **Hybrid (50/50)**. Hook with the human feeling or painful status quo, not specs.
- **Solution-Aware:** Lead with **Hybrid (33/67)** or **`P01` / `P02` / `P08`**. Show why the *new mechanism* beats old alternatives.
- **Product-Aware / Most-Aware:** Lead with **Purchase-First (`P03`, `P05`, `P09`, `P10`)**. Lead with social proof, offer, scarcity, and frictionless CTA.

## Google ABCDs Enforcement (Mandatory)
1. **Attract:** Drop straight into action/emotion in `0–3s` (human face or kinetic visual interrupt).
2. **Brand:** Introduce logo, product, or spoken brand name **within the first 5 seconds** (visual + audio).
3. **Connect:** Single clear emotional thread — never cram 5 unrelated messages into 30 seconds.
4. **Direct:** Explicit, low-friction CTA in the final `4–6s` (visual button/URL + spoken command + urgency/risk-reversal).

## `beat_sheet.json` Schema

```json
[
  {
    "beat_id": "B01",
    "start_sec": 0,
    "end_sec": 3,
    "scope": "emotional",
    "intensity_1_to_10": 7,
    "abcd_pillar": "Attract",
    "visual": "Tight close-up of exhausted founder staring at 47 unread tabs at 11:42 PM",
    "on_screen_text": "Still working at midnight?",
    "vo_script": "You didn't start a business just to spend your nights fighting spreadsheets.",
    "audio_sfx": "Soft clock tick + heavy exhale"
  }
]
```

## Gate
- Present `category_choice.md`, `ad_script.md`, and `hook_variants.md` to the user.
- Flip `gates.script_locked = true` once approved, then hand off to `02-emotional-scope-and-buying-psychology`.
