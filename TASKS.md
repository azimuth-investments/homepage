# Landing Page Task List

Work plan to take azimuthinvestments.ca from "good-looking brochure" to a landing page
that converts. Ordered by impact. Every task names the file(s) it touches.

Status key: `[ ]` todo · `[~]` in progress · `[x]` done

---

## P0 — Blockers (the page is losing visitors today)

> **All five P0 tasks are complete** (see the Week 1 section at the bottom for what
> shipped and what still needs a human). Details below are kept as the record of what
> each task covered.

### [x] 1. Mobile navigation is missing entirely
`assets/css/main.css:889` sets `.site-nav ul { display: none; }` below 900px with nothing
in its place. On a phone there is no nav, no section links, and — critically — no
"Get in touch" button. Mobile is likely the majority of first-touch traffic.

- Add a hamburger toggle (button + `aria-expanded`, small inline JS in `_layouts/default.html`)
  opening a full-screen or slide-down menu.
- At minimum, keep the `.nav-cta` visible at all breakpoints even before the menu ships.
- Test at 375px, 414px, 768px.

### [x] 2. Content is invisible without JavaScript
`.reveal { opacity: 0 }` (`main.css:877`) is only cleared by the `IntersectionObserver` in
`_layouts/default.html:22`. If JS fails, is blocked, or the observer errors, most of the
page renders blank — including to some crawlers and preview bots.

- Add `<noscript><style>.reveal{opacity:1;transform:none}</style></noscript>`.
- Better: set the reveal styles from JS (add a `.js-reveal` class to `<html>` first) so
  no-JS is the safe default.

### [x] 3. Form reports success when submission failed
`_layouts/default.html:50-53` — `fetch` only rejects on network errors. A 404, 500, or a
misconfigured Netlify Forms endpoint resolves normally, so the button still shows
"Message sent ✓" and the lead is silently lost.

- Check `response.ok` on both fetches; treat the Netlify Forms POST as the one that
  must succeed, the Notion write as best-effort.
- Show the `.form-error` message on failure with the mailto fallback.

### [x] 4. No client-side validation or real success state
The form carries `novalidate` (`_includes/contact-cta.html:19`) but implements no
validation to replace it, and success is just a button label change — no confirmation, no
next step, no way to measure it.

- Validate required fields (first name, email) inline with `aria-describedby` errors.
- Replace the form with a proper confirmation panel on success: what happens next, the
  48-hour response promise, a calendar link if there is one.
- Add `aria-live="polite"` to the status region so screen readers hear the result.

### [x] 5. Zero analytics — conversion is unmeasurable
No GA4, no Plausible, no event tracking anywhere in the repo. Every task below is a guess
until this lands.

- Add a lightweight, privacy-friendly analytics script (Plausible or Fathom; GA4 if
  a wider stack is needed) in `_layouts/default.html`.
- Track: form submit success, CTA clicks (`hero-actions`, `nav-cta`, `service-link`),
  case-study card clicks, scroll depth.
- Gate it on `jekyll.environment == "production"` so local dev does not pollute data.

---

## P1 — Credibility (a brand-new firm asking for trust)

### [ ] 6. Add a "Who we are" section
The site never says who is behind Azimuth. Founders handing over equity or a CTO seat buy
the person, not the copy. This is the single biggest missing block on the page.

- New section on `index.html` between Approach and Case Studies: name(s), photo, one
  paragraph of relevant operating/investing history, LinkedIn link.
- Needs a headshot in `assets/images/`.

### [ ] 7. Resolve the case-study provenance question
`_case_studies/fleetwise-fractional-cto.md` and `meridian-health-series-a.md` read as
illustrative examples. Published as-is they look like real client work, which is a
credibility (and potentially legal) risk for a new firm.

- Either replace with real, permissioned engagements (named or anonymised — "a Series A
  health-tech company"), or label them clearly as illustrative scenarios.
- Decision needed from the founder before any further case-study work.

### [ ] 8. Replace the placeholder hero stats
`index.html:41-54` shows "3 core disciplines / 1 trusted partner / ∞ founder ambition".
It reads as filler and undercuts the section that should carry the strongest proof.

- Swap for real numbers where they exist (capital deployed, years operating, companies
  advised, exits) — or remove the strip and give the hero more breathing room.

### [ ] 9. Add trust signals below the fold
Nothing on the page is third-party verifiable.

- Client logos (with permission), a short testimonial pull-quote, or sector/portfolio
  badges. Even two lines of attributed praise outperform another paragraph of self-description.

### [ ] 10. Privacy policy page
The form promises "We'll never share your details with third parties"
(`_includes/contact-cta.html:57`) while writing submissions to Netlify and Notion, with no
policy page anywhere. A `.ca` domain collecting personal data brings PIPEDA obligations;
EU visitors bring GDPR.

- Add `privacy/index.html`: what is collected, where it is stored (Netlify, Notion),
  retention, contact for deletion requests.
- Link it from `_includes/footer.html` and from the form's privacy note.

### [ ] 11. Sharpen the hero proposition
"A steady hand on your true north" is atmospheric but does not say what Azimuth does or
who it is for. A visitor should know within three seconds.

- Test a specific alternative in the sub-headline: stage, cheque size, sectors, geography.
- Make the two CTAs asymmetric — one primary action ("Book an intro call"), one secondary.

---

## P2 — Conversion & polish

### [ ] 12. Give each service its own destination
All three `service-link` anchors in `index.html` point to `#contact`. Buyers of "Fractional
CTO" and "Investment" have different questions and deserve different pages.

- Either build `/services/<slug>/` pages, or at minimum deep-link to the contact form with
  the Service select pre-filled via a query parameter.

### [ ] 13. Add a booking link
A form with a 48-hour promise is a slower path than a calendar. Add a Cal.com/Calendly link
next to the form and in the nav CTA for people ready to talk now.

### [ ] 14. Accessibility pass
- No skip-to-content link in `_layouts/default.html`.
- Focus styles exist only on form fields (`main.css:434`); add a visible `:focus-visible`
  ring on all links and buttons.
- Decorative glyphs (`✉`, `◎`, `⧗`, `◈`) in the contact and pillar blocks are read aloud —
  wrap in `aria-hidden="true"`.
- `html { scroll-behavior: smooth }` and all `.reveal` transitions should be disabled under
  `@media (prefers-reduced-motion: reduce)`.
- Check `--sand`/`--slate-lt` text on `--cream` against WCAG AA (4.5:1).

### [ ] 15. Fill in the responsive gaps
One breakpoint at 900px does all the work. Add a small-phone pass (≤480px) for hero type
scale, the stat strip, and form padding; check the 900–1200px tablet band where the hero
grid gets cramped.

### [ ] 16. Performance
- `fonts.googleapis.com` is render-blocking in `_layouts/default.html:8`; add
  `<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` and consider
  self-hosting the two families to drop a third-party round trip.
- Add `width`/`height` to any raster images to stop layout shift.
- Run Lighthouse on mobile and record the baseline before/after these changes.

### [ ] 17. Missing site furniture
- `404.html` — currently visitors hitting a bad URL get Netlify's default.
- `apple-touch-icon.png` and a fallback `favicon.ico`; only an SVG favicon is wired up.
- Verify the `og-image.png` renders correctly in the LinkedIn Post Inspector and on iMessage.

### [ ] 18. Harden the Notion function
`netlify/functions/notion-contact.js` accepts any POST. Add basic rate limiting or a
shared-secret/origin check so the Notion database cannot be flooded, and confirm the
honeypot is actually rejected server-side rather than written as a row.

### [ ] 19. First real blog post
`_posts/` is an empty scaffold, so the Blog nav item and homepage section stay hidden. One
substantive post on how Azimuth evaluates a technical due diligence — the kind of thing a
founder searches for — starts the SEO clock and gives the nav its fifth item.

---

## Suggested sequence

1. ~~**Week 1 — stop the bleeding:** tasks 1, 2, 3, 4, 5.~~ **Done.**
2. **Week 2 — earn trust:** tasks 6, 7, 8, 10. Who you are, honest proof, privacy.
3. **Week 3 — sharpen:** tasks 9, 11, 12, 13.
4. **Ongoing:** 14–19 as polish, with the Lighthouse baseline recorded before task 16.

---

## Week 1 — shipped

All five P0 tasks are implemented and verified in a real browser (36-check Playwright
run covering mobile nav, no-JS rendering, validation, and the form's success/failure
paths).

**1. Mobile nav** — hamburger toggle in `_includes/nav.html`, drop-down panel styling in
`main.css`, open/close logic in `_layouts/default.html`. Closes on link click, on Escape
(returning focus to the button), and automatically when the viewport grows past 900px.
Worth knowing: `.site-nav` carries a `backdrop-filter`, which makes it the containing
block for `position: fixed` descendants — a full-screen overlay silently collapsed to the
height of the nav bar and pushed its links off-screen. The panel is positioned
`absolute` against the nav instead. Anything fixed-position added inside that bar later
will hit the same trap.

**2. No-JS fallback** — the `.reveal` rules are now scoped to `.js`, a class set by a
one-line inline script in `<head>`. With JS off the page renders fully visible instead of
blank. The `IntersectionObserver` call is also feature-detected now.

**3. Form failure detection** — the Netlify Forms POST is checked with `response.ok`, so a
404/500 surfaces the error message and re-enables the button instead of reporting success.
The Notion write is explicitly best-effort: it is caught and logged, and a Notion outage no
longer costs a lead.

**4. Validation & success state** — required-field and email-format checks with inline
`aria-describedby` errors, focus moved to the first invalid field, errors clearing as the
visitor corrects them. On success the form is replaced by a confirmation panel restating
the 48-hour promise, with focus moved to it.

**5. Analytics** — provider-agnostic `track()` helper plus a Plausible tag gated on both
`JEKYLL_ENV=production` and a configured domain. `data-track` attributes are on the hero
buttons, nav CTA, service links, and case-study cards; form submissions, validation
errors, and scroll depth are also tracked. See README for the event table.

### Needs a human before this is live

- **Set `analytics.plausible_domain` in `_config.yml`** — deliberately left empty, so no
  analytics are collected until the account exists. Every other part of task 5 is wired up
  and will start reporting the moment it is filled in.
- **Confirm the form end-to-end on a Netlify deploy preview.** The failure and success
  paths were tested against mocked responses; the real Netlify Forms endpoint and the
  Notion function need one live submission to confirm the environment variables and the
  Notion property mapping still line up.
