# GreenKey Properties — Real Estate Demo Website

> **Note:** This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

A complete professional demo website for a real estate agency, built for Muhammad Ali's website-client sprint. **It has not been published** — this is a local folder only. Intended live URL: https://muhammadaliprofser.github.io/realestate-demo/

**Agency (sample):** GreenKey Properties, Lahore. Sample phone/WhatsApp **0300-1234567**. All listings, prices (Rs lakh/crore style), agents and reviews are sample content, labelled "Demo website — sample content" in the top bar, footer and page copy. Footer credit: "Demo website by Muhammad Ali — Web Developer".

**Language:** Entire site in professional English — headings, buttons, forms, validation messages, toasts, meta/OG text, alt text and WhatsApp messages.

## Colour design — Forest Green + Cream + Coral
Bold but natural three-colour identity, no neon or garish gradients; solid professional buttons with a 3D press edge; WCAG AA contrast for text and buttons; photos lightly graded (`saturate(.94) contrast(1.03)`).
- Forest green `#14532d` · deep forest `#0d3b21` · mid green `#1e6b45` · soft tint `#e3efe4` / `#b9d6bf`
- Cream `#faf6ec` · deeper cream `#f3ead6` · warm paper `#fffdf7`
- Coral `#c73e1d` (buttons/accents, AA on white) · coral dark `#a93215` · coral soft `#fdeee7` · coral bright `#ff8a66` (on dark green)
- Ink `#1c2a20` · muted text `#4c5a4f` · border `#ddd5bf` · gold detail `#b8862b`
- Dark mode: deep green-black `#0c1a11` surfaces with cream text, saved in `localStorage`.

## Pages (hash navigation, breadcrumbs, mega menu)
- **Home** (`#home`) — layered 3D hero (arch photo, floating glass price/rating cards, parallax orbs, mouse tilt), quick search bar, featured listings, bento "Why GreenKey" grid, drag/swipe popular-areas rail, fan-out interior photo cards, testimonial slider, FAQ accordion, WhatsApp CTA band. Headline, photo and both CTAs fit the first screen, including short (~570px) viewports.
- **Properties** (`#properties`) — 12 sample listings with real Unsplash photos, type pills with glide indicator (All / Houses / Apartments / Plots / For Rent / Saved), keyword search, price-range filter, bedrooms filter, sorting, result count, empty state with reset.
- **Agents** (`#agents`) — 6 agent cards with portrait avatars, sales/experience/rating stats, WhatsApp contact and "View Homes" filtering.
- **Calculator** (`#calculator`) — mortgage/EMI calculator: home price, down payment %, years and interest rate sliders → monthly payment, loan/interest/down-payment legend with proportion bar, "Send This Estimate on WhatsApp".
- **About** (`#about`) — photo banner, bento story/values grid, FAQ accordion.
- **Contact** (`#contact`) — visit booking form (validation, Pakistani mobile check, consent custom checkbox, spam honeypot, button-to-progress state, WhatsApp confirmation), saved visits list and saved homes list, both with hold-to-confirm delete.

## Working features
- Property detail modal with swipe/button/thumbnail gallery, specs grid, agent line, Book a Visit (prefills the form), WhatsApp enquiry, and one-tap monthly-payment estimate for that home.
- Favourites with liquid heart pop animation, header count badge, saved in `localStorage`, "Saved" filter pill.
- Expanding header search, mega menu (closes on link click, Escape, outside click and toggle), sticky compact header, mobile menu.
- Radial quick-action menu (Call / WhatsApp / Book a Visit) replacing floating buttons.
- Dark/light mode toggle with squash animation, saved preference; skeleton loading with smooth handoff; toast stack; scroll progress bar; scroll-driven reveals; animated number counters; magnetic main CTA (desktop pointer only); tilt property cards; drag-scroll + scroll-snap rails; ghost buttons; fluid `clamp()` typography; focus rings; spacing/gutter tokens; `prefers-reduced-motion` respected.
- Cookie consent as a slim full-width bottom strip, delayed, never covering the headline or CTAs.
- Newsletter form with email validation; footer type links pre-filter the listings.
- Fully responsive for mobile, tablet and laptop; names and prices stay large and readable.

## Skill-pack ideas used (techniques only — no repo code copied or run)
- **MengTo 3D Web Skills** — scroll-reveal choreography, layered soft shadows, glass panels with backdrop blur on hero cards.
- **Agami Design Skills** — one hero moment, design tokens, every state handled (loading/empty/error/saved), honest sample labelling, motion disabled under reduced-motion.
- **Oil UI** — native CSS motion with a custom `cubic-bezier(.22,1,.36,1)` ease, transform/opacity-only animation, 3D button press feedback.
- **UI/UX Pro Max** — design-system approach: one palette, Fraunces + Figtree pairing, WCAG contrast, 44px touch targets, one SVG icon family (no emoji icons).
- **Walk-In** — make the place feel real: large real home photo first, photo banners on inner pages, every path ends in a real action (Book / Call / WhatsApp).
- **Marketing Skills** — five-second value-proposition headline, one primary CTA repeated, prices upfront for trust, RealEstateAgent JSON-LD schema, meta/OG copy.

## Checklist status
- [x] `index.html` — single-file site, all CSS/JS inline; only Google Fonts + Unsplash images external (photo IDs verified live, lazy loading, alt text, gradient fallback)
- [x] `privacy.html`, `terms.html`, `404.html` — matching Forest Green/Cream/Coral design, English, favicon, dark mode from saved preference
- [x] `sitemap.xml`, `robots.txt` — absolute URLs for https://muhammadaliprofser.github.io/realestate-demo/
- [x] `favicon.svg`, `og-image.svg` (1200×630)
- [x] Meta title/description, canonical, Open Graph + Twitter cards with absolute URLs, JSON-LD, CSP meta allowing fonts/Unsplash
- [x] Analytics placeholder comment only — no fake GA ID; no secrets anywhere
- [x] Zero dead links (`href="#"` = 0), zero duplicate IDs, JS syntax checked

## Publishing notes (when approved)
- **Force HTTPS:** after enabling GitHub Pages, tick **Settings → Pages → Enforce HTTPS** so the demo always loads over a secure connection.
- This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.
