# Level Up Conference Website — Project Work Report

**Prepared for:** Caden Whitt · WhittWorks Studio
**Project:** Level Up — Men's Faith Conference (flagship single-file web build)
**Engagement window:** June 23–26, 2026
**Environment:** Claude Code (Anthropic CLI)
**Report generated:** June 26, 2026

---

## Overview

Over four days of focused development, Caden Whitt designed, directed, and shipped a complete, production-grade marketing website for the Level Up men's faith conference. The build was executed as a single self-contained HTML deliverable — every image, logo, speaker photo, and asset embedded directly into the file — engineered to run fully offline and deploy anywhere without dependencies.

The work spanned sixteen dedicated working sessions and covered the full product lifecycle: discovery and reference research, brand integration, custom animation engineering, responsive layout design, copywriting, content architecture, contact-form integration, legal/compliance drafting, a formal security and performance audit, version control, and live deployment. Across the engagement, more than 330 individual design and engineering directives were issued and resolved, representing roughly **16.6 hours of hands-on production time**.

---

## Executive summary

| Metric | Value |
|---|---|
| Engagement length | 4 days (June 23–26, 2026) |
| Dedicated working sessions | 16 |
| Design & engineering directives executed | 330+ |
| Hands-on production time | **~16.6 hours** |
| Final deliverable | Single self-contained `index.html` (~4.1 MB, fully embedded, offline-capable) |
| Deployment | GitHub → Netlify, fronted by GoDaddy domains |
| Live domains | `levelup-men.com`, `levelupmensconference.com` |

### Headline accomplishments

- **Founded and branded a design studio** — *WhittWorks Studio* — and credited the build under it, linked to a professional LinkedIn presence.
- **Architected a complete conference website from the ground up**, benchmarked against best-in-class reference sites and rebuilt around original Level Up content and identity.
- **Engineered a custom interactive animation system** — the signature spinning, ember-throwing Four-Fires emblem with click-to-replay behavior — tuned across dozens of motion, timing, and particle iterations.
- **Designed a persistent floating navigation system** ("the island") that holds position while the page scrolls behind it.
- **Integrated live registration and contact pipelines** — dual event registration funnels and a working inbound contact form routed to the conference team.
- **Authored full site copy and legal framework**, including privacy policy and terms drafted with Alabama compliance in mind.
- **Commissioned and directed AI-enhanced speaker photography** and a complete "Meet the Leaders" presentation grid.
- **Commissioned a formal security and performance hardening audit** of the codebase, then established version control and shipped to production.

---

## Phase-by-phase project record

### PHASE 1 — Discovery & Initial Build *(June 23 · ~48 min)*

Launched the project by researching two benchmark conference sites and an existing content source, then directed a from-scratch rebuild that preserved the established Level Up logo and color identity while modernizing the overall experience. Established the foundational design language and produced the first fully shareable, asset-embedded build of the site in a single session.

**Key deliverables:** Foundational site architecture · brand-preserving redesign · first self-contained shareable build.

---

### PHASE 2 — Hero Identity & Visual Hierarchy *(June 23 · ~34 min)*

Directed a precision refinement of the hero section, calibrating the primary logo and headline typography to an exact visual hierarchy. Sourced and positioned the Four-Fires identity mark, color-matched the headline treatment to the brand palette, and aligned every element to a deliberate, balanced composition — refined to single-pixel accuracy.

**Key deliverables:** Finalized hero composition · logo scaling and placement system · brand-matched typography.

---

### PHASE 3 — Call-to-Action & Symmetry System *(June 23 · ~33 min)*

Designed a balanced dual-column hero layout, establishing matched logo-and-button pairings on both sides of the fold. Engineered the proportional relationship between headline, supporting copy, and call-to-action buttons, then tuned alignment and spacing to a precise, professional finish.

**Key deliverables:** Symmetrical CTA layout · proportional spacing system · pixel-tuned alignment.

---

### PHASE 4 — Events Module & Motion Branding *(June 23 · ~35 min)*

Architected the upcoming-events module, presenting both conference cities in a clean side-by-side layout. Engineered an animated brand marquee ("Real Men. Real Faith. Next Level.") with a continuous, seamless loop, tuning its speed and weight for a polished, broadcast-quality feel. Refined supporting copy to its final voice.

**Key deliverables:** Dual-event module · seamless animated marquee · finalized event copy.

---

### PHASE 5 — Asset Management Checkpoint *(June 23 · ~1 min)*

Performed a working-file audit to confirm the canonical build location and maintain a clean, single-source-of-truth workflow.

---

### PHASE 6 — Brand Integration, Animation & Speaker Program *(June 24 · ~157 min)*

The project's largest content-development session. Integrated the official Four-Fires Tribe vertical logo, then conceived and engineered the conference's signature motion piece: a fire emblem that spins on scroll-in and emits ember particles before settling — refined across multiple timing, speed, and particle passes. Built out the registration experience by wiring both event buttons to their live Google Forms, established the inbound contact channel, and integrated the Four-Fires Tribe partnership link. Directed AI-driven restoration and enhancement of speaker photography and assembled the speaker/panel presentation grid, including a distinctive treatment for the forthcoming athlete panel.

**Key deliverables:** Four-Fires logo integration · signature ember animation · live registration funnels · contact channel · enhanced speaker imagery · speaker grid.

---

### PHASE 7 — Navigation System, FAQ & Consolidation *(June 24 · ~118 min active)*

Engineered the persistent floating "island" navigation — a fixed header that remains anchored while the background scrolls past it — and calibrated its internal scaling. Integrated the conference FAQ content. Most significantly, issued and executed a decisive consolidation mandate: collapsing a sprawl of working files into one coherent, fully self-contained, offline-capable `index.html` — the architectural decision that defined the rest of the project.

**Key deliverables:** Floating navigation system · FAQ integration · single-file architecture consolidation.

---

### PHASE 8 — Interaction Design & Content Architecture *(June 25 · ~189 min active)*

Elevated the fire emblem from a passive animation to an interactive, click-to-replay experience, tuned across numerous rotation and particle iterations. Reset and restructured the conference schedule for clarity, and rebuilt the speaker program into a polished two-row, six-member grid with full keynote session descriptions. Initiated the section-divider design system — distinguishing sections that "flow together" from those requiring a deliberate visual break — and developed a custom arrow divider inspired by the "L" in the Level Up logo, exploring the concept in depth through Claude Design. Established the production deploy/assets folder structure.

**Key deliverables:** Interactive fire animation · restructured schedule · six-member speaker grid with keynote copy · custom divider system · production file structure.

---

### PHASE 9 — Divider Refinement & Cross-Device QA *(June 25 · ~46 min active)*

Replaced the section dividers with a refined custom arrow asset, slimmed and extended to specification with seamless color-matching. Conducted mobile quality assurance, diagnosing and resolving a button-contrast rendering issue on the responsive menu.

**Key deliverables:** Finalized divider asset · mobile QA and contrast fix.

---

### PHASE 10 — Copy Strategy & Go-Live Infrastructure *(June 25 · ~77 min active)*

Authored and refined the site's core messaging, including the "Two Cities, One Mission" positioning and the "Meet the Leaders at Level Up" section. Led the first production go-live effort, diagnosing a complex DNS configuration where the domain registrar (GoDaddy) and DNS management (Squarespace/NS1) were split — and mapping the path to resolution and hosting.

**Key deliverables:** Core messaging finalized · DNS diagnosis · deployment roadmap.

---

### PHASE 11 — Editorial Polish *(June 25 · ~7 min)*

Executed a rapid, high-density editorial pass across the speaker and panel biographies, tightening punctuation, voice, and line balance for a clean, professional read.

**Key deliverables:** Polished speaker and panel copy.

---

### PHASE 12 — Social Presence & Deployment Planning *(June 25 · ~20 min)*

Established the site's social sharing identity — designing the Open Graph share thumbnail and favicon — and locked in the Netlify-to-GoDaddy deployment strategy to carry those assets through to production.

**Key deliverables:** Share thumbnail · favicon · deployment plan.

---

### PHASE 13 — Divider Finalization *(June 25 · ~24 min)*

Finalized the section-divider asset, directing a precise extension of the divider's midsection from a high-resolution source with exact thickness preservation and seam color-matching.

**Key deliverables:** Production-ready divider asset.

---

### PHASE 14 — Brand Launch, Legal Framework & Form Integration *(June 25 · ~98 min)*

The project's most concentrated session, taking the site from near-complete to launch-ready. Founded **WhittWorks Studio** as the design brand, integrated a tasteful designer credit, and linked it to a professional LinkedIn profile (with a same-session trademark/LLC availability check). Integrated a working inbound contact form via FormSubmit, routed to the conference team and validated with a live test. Authored a complete privacy policy and terms of service drafted with Alabama compliance in mind. Performed a comprehensive final copy and layout pass — refining headlines, calls to action, the Ephesians 1:17 banner, and footer messaging — and removed redundant sections to tighten the experience.

**Key deliverables:** WhittWorks Studio brand launch · LinkedIn-linked designer credit · live contact form · privacy policy & terms · final copy and layout pass.

---

### PHASE 15 — Share-Asset Verification *(June 25 · ~1 min)*

Verified the social share thumbnail's behavior to ensure correct rendering across platforms.

---

### PHASE 16 — Security Audit, Version Control & Production Launch *(June 25–26 · ~107 min active)*

Commissioned a formal hardening review of the complete codebase, escalating to the highest available model tier and authorizing delegated multi-agent analysis to surface weaknesses, inefficiencies, and optimization opportunities. Acted on the findings with code cleanup and image compression, then established professional version control through a GitHub repository ahead of deployment. Engineered an engagement-tracking counter for the Four-Fires emblem (capturing genuine user interactions), debugged it to a working state, finalized the multi-domain strategy, and pushed the site live to production via Netlify.

**Key deliverables:** Formal security & performance audit · code optimization · GitHub version control · engagement analytics counter · production deployment.

---

## Cumulative production time

| Day | Sessions | Production time |
|---|---|---|
| June 23 | 5 | ~2.9 hrs |
| June 24 | 2 | ~4.6 hrs |
| June 25 | 8 | ~7.3 hrs |
| June 26 (early) | 1 | ~1.8 hrs |
| **Total** | **16** | **~16.6 hrs** |

---

## Final state of delivery

- **Canonical deliverable:** `deploy/index.html` — ~4.1 MB, every asset embedded, fully offline-capable and portable.
- **Asset library:** Complete archive of source logos, event posters, enhanced speaker photography, divider assets, and social imagery, preserved for future iteration.
- **Infrastructure:** GitHub version control → Netlify hosting, fronted by GoDaddy domains (`levelup-men.com`, `levelupmensconference.com`).
- **Live registration:** Two free conference events — Pace, FL (Oct 23–24, 2026) and Knoxville, TN (Nov 13–14, 2026) — each wired to its registration funnel.
- **Inbound contact:** Validated FormSubmit pipeline to the conference team.
- **Brand credit:** "Designed by WhittWorks Studio," linked to a professional LinkedIn profile.

### Outstanding item

A single integration remains open: the "Join The Brotherhood" call-to-action in the Four-Fires section is staged with a placeholder link, pending the partner registration form to complete the hookup.

---

*Project record compiled from 16 Claude Code working sessions, June 23–26, 2026.*
