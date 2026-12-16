# NBG Asset Library

Comprehensive library of NBG brand assets for presentations.

**Base path:** `${CLAUDE_PLUGIN_ROOT}/assets/` (every path below is relative to it)

---

## Asset Summary

| Category | Count | Description |
|----------|-------|-------------|
| Icons (PNG, duotone) | 338 | Brand icons in 20 categories, duotone teal on transparent |
| Duotone icons (SVG) | 19 files | Official duotone style: library + functional + 17 themed sets |
| Illustrations | 21 PNG, 1 PDF, 9 SVG splash | Digital app illustrations + splash set |
| Logos | 10 PNG + 3 SVG | App icons and wordmarks + NBG/App/Go4more reference boards |
| Backgrounds | 4 | Brand gradient/pattern backgrounds (SVG) |
| Screenshots | 117 | Product UI screenshots |

---

## Icons

**Path:** `assets/icons/`
**Total:** 338 icons across 20 categories

### Categories

| Folder | Count | Best For |
|--------|-------|---------|
| `money/` | 32 | Payments, transfers, loans, wallets |
| `documents/` | 35 | Contracts, IDs, applications, files |
| `devices/` | 26 | Cards, phones, laptops, POS, ATM |
| `media/` | 29 | Browsers, scanning, printing, QR |
| `security/` | 25 | Authentication, protection, fraud |
| `people/` | 19 | Customers, advisors, groups |
| `basics/` | 30 | Actions, UI, transfers, warnings |
| `contact/` | 17 | Email, chat, phone, location |
| `system/` | 16 | Settings, cloud, dashboard |
| `time-date/` | 16 | Calendars, clocks, scheduling |
| `direction/` | 12 | Maps, pins, targets |
| `hands/` | 12 | Touch, gestures, card interactions |
| `buildings/` | 15 | Bank, home, mortgage, property |
| `graphs/` | 8 | Charts, analytics, growth |
| `shopping/` | 13 | Retail, discounts, e-commerce |
| `life-stages/` | 10 | Milestones, achievements, health |
| `travel/` | 9 | Cars, flights, international |
| `entertainment/` | 5 | Dining, lifestyle, tickets |
| `nature/` | 4 | Sustainability, environment |
| `weather/` | 5 | Insurance, protection |

### Icon Usage Rules

1. **Use them as they are**: the PNGs are already duotone teal (`#087681` structure, `#13A4AD`
   accents) on transparent. Place them on white or a light fill. The deck spec has no tint for
   card icons or free images; only a process step redraws its icon white on its teal tile.

2. **Never use icons without text**: always pair with a label or heading

3. **Consistent sizing per slide**: all icons same size
   - Inline/list icons: 48px
   - Feature callouts: 64-80px

4. **One icon per item**: don't stack multiple icons

5. **Never crop icons**: always preserve full image and aspect ratio

### When to Use Icons

- Infographic slides: visual anchors for each item
- Callout slides: pair with each callout
- Benefits lists: one icon per benefit, aligned left
- Section dividers: single large icon for reinforcement

**Do not use icons** on text-heavy slides or slides with screenshots.

See `assets/icons/INDEX.md` for complete icon reference.

### Icon Workflow Decision Guide

**When to use EXISTING icons (338 available):**

- Standard banking concepts (cards, payments, accounts)
- Common UI elements (arrows, settings, notifications)
- Status indicators (success, error, warning)
- Business categories (devices, documents, people)

**When to use Icon Designer agent:**

- Highly specific concept not in library (e.g., "AI-powered mortgage analyzer")
- Custom metaphor combining multiple concepts
- Brand-new product or feature without existing icon
- Unique illustration style requirement

**Decision Flowchart:**

```
Need an icon?
    │
    ├─> Check assets/icons/ folders first
    │       │
    │       ├─> Found suitable icon? → USE IT (as it is, no tint)
    │       │
    │       └─> No match? → Use Icon Designer agent
    │
    └─> Always prefer existing icons when possible
        (consistency > novelty)
```

---

## Duotone Icons (SVG): official style

**Path:** `assets/icons-duotone/`

The official NBG icon style is **duotone**: stroke-based teal outlines with accent details (`#087681` primary + `#13A4AD` accent), the same style as the PNG set above.

| Asset | What it is |
|-------|-----------|
| `icons-duotone-library.svg` | Full duotone reference sheet (~116 icons x 3 sizes) |
| `icons-functional-library.svg` | Mono functional UI icon set (`#162020`, 1.5 stroke) |
| `sets/*.svg` | 17 themed sets: currency, device, social, QR, PFM, card and transaction states, progress, table statuses, bank and browser logos, product |

**These are reference sheets, not slide assets.** Each file holds several icons, often in light and
dark variants side by side, so placing one on a slide places the whole sheet. Use them to find an
icon and to calibrate a new one. For a slide, use a single PNG from `assets/icons/`, or generate one
with `/create-icon` or the `icon-designer` agent (spec in `icons.md`). Never recolour a duotone
icon to a single tint.

## Backgrounds

**Path:** `assets/backgrounds/` (4 files: `bg-default`, `bg-colours`, `bg-web` SVG + `bg-dm-colours` PNG). Use behind hero or section visuals, never behind body text.

---

## Illustrations

**Path:** `assets/illustrations/`
**Total:** 21 PNG and 1 PDF, plus the 9 SVG splash set
**Style:** Teal line-art on transparent background, glassmorphic panels

**Never in a presentation.** These library illustrations (PNG, PDF and the `splash/` SVGs) are mockup placeholders for app screens, not deck art (owner rule, 2026-12-16). A slide that needs a picture takes a generated illustration (`decks:illustrator`), library icons, or no picture.

### Available Illustrations

| Filename | What it Shows | Use When |
|----------|---------------|----------|
| `Account.png` | NBG account card (glassmorphic) | Account overview, balance display |
| `Application.png` | 5-tile app product suite | Product overview, onboarding |
| `Application_Approved.png` | Document + coins + checkmark | Loan approval, success |
| `Application_rejected.png` | Document + coins + red X | Rejection, error state |
| `Appointment.png` | Calendar illustration | Scheduling, appointments |
| `Approval.png` | Stacked clipboards + checkmark | General approval, verification |
| `card.png` | Contactless bank card | Card products, virtual cards |
| `Gift.png` | Gift box with badges | Rewards, offers, promotions |
| `go_for_more.png` | Go For More logo tile | Rewards program slides |
| `Growth.png` | Bar + line chart | Performance, KPIs, growth |
| `insurance.png` | Umbrella with rain | Insurance, protection |
| `investments.png` | 3D bar chart | Investment products, portfolio |
| `Investments_check.png` | Chart + checkmark | Confirmed investment |
| `Loan_application.png` | Document + coins (neutral) | Loan in progress, pending |
| `moneybox.png` | Box with euro coins | Savings, deposits |
| `notification.png` | Two envelopes | Notifications, messages |
| `Tasks.png` | Checklist + checkmark | Task completion, onboarding |
| `Teens_card.png` | Card with teen avatars (portrait) | Youth products |
| `Teens_card_horizotal.png` | Card with teen avatars (landscape) | Youth products |
| `Transfer.png` | Two phones + IRIS | P2P transfers, IRIS payments |
| `unfriend.png` | Person with remove badge | Remove/unlink actions |

### Illustration Rules

1. **Never crop**: always show full illustration
2. **Preserve aspect ratio**: never stretch
3. **Light backgrounds only**: won't work on dark slides
4. **One per slide, except one generated set**: never combine library illustrations; several
   generated illustrations may share a slide when they come from the same deck set, one per card
   or column at the same size (see Generated illustrations)
5. **Use with image-left/right layouts**: as visual anchor with text
6. **Don't mix with screenshots**: different visual purposes

A 9-piece SVG **splash** set (investments, insurance, loan, p2p, moneybox, cyber protection, remote service, maintenance) lives in `assets/illustrations/splash/` for Internet Banking promo styling.

See `assets/illustrations/INDEX.md` for complete reference.

### Generated illustrations

When the user has a `GEMINI_API_KEY`, `decks-py illustrate` draws illustrations in one house style
for the ideas a library picture cannot show (a vision, an operating model, people and AI agents
at work, today against tomorrow); without a key the library above is used. The style: premium
isometric vector, flat colour with two-tone shading, simple faceless people, AI agents as small
cyan rounded-hexagon orbs with a white sparkle, generous white space. A picture carries no text,
letters, numbers or logos: every word and figure is slide text beside it. The first illustration
of a deck is its style anchor; every other one is drawn with the anchor as a reference.

The image model may use only these colours (`illustration.palette` in `tokens.yaml`). They live
inside pictures and never become a slide fill or text colour.

| Colour | Hex |
|---|---|
| Deep teal | `#003841` |
| Teal | `#007B85` |
| Cyan | `#00ADBF` |
| Soft teal | `#13A4AD` |
| Pale teal | `#CDEBEE` |
| Light grey | `#EEF1F0` |
| White | `#FFFFFF` |

Each file is trimmed to its subject, at most 1600 px on the long side, saved as an RGBA PNG with
its outer white made transparent, so it sits clean on white and on tinted cards.

---

## Logos

**Path:** `assets/logos/`
**Total:** 10 PNG logos, plus 3 SVG reference boards (`app.svg`, `go4more.svg`, `nbg.svg`: look-up sheets, not for slides)

### Available Logos

| Filename | What it Is | Use On |
|----------|-----------|--------|
| `NBG.png` | NBG emblem only (oval) | Compact placements |
| `National_Bank_of_Greece_Light.png` | English wordmark, dark text | Never on slides (Standard #10); English-language material outside decks, light backgrounds |
| `National_Bank_of_Greece_Light_dark.png` | English wordmark, light text | Never on slides (Standard #10); English-language material outside decks, dark backgrounds |
| `Retail_Mobile_Banking.png` | Retail Mobile app icon | Light backgrounds |
| `Retail_Mobile_Banking_dark.png` | Retail Mobile app icon | Dark backgrounds |
| `Business_Mobile_Banking.png` | Business Mobile app icon | Dark backgrounds |
| `Next.png` | Next app icon | Dark backgrounds |
| `NBG_authenticator.png` | Authenticator app icon | Teal backgrounds |
| `go_for_more_light.png` | Go For More wordmark | Light backgrounds |
| `go_for_more_dark.png` | Go For More wordmark | Dark backgrounds |

### Logo Rules

1. **Never stretch or crop**: preserve aspect ratio
2. **Match variant to background**: light logos on light, dark on dark
3. **App icons only when relevant**: only for slides about that app
4. **Minimum size**: never below 80px on longest dimension
5. **Clearance**: leave at least half logo height as whitespace around it

See `assets/logos/INDEX.md` for complete reference.

---

## Screenshots

**Path:** `assets/screenshots/`
**Total:** 117 screenshots across 5 products

### Product Folders

| Folder | Product | Type |
|--------|---------|------|
| `retail-mobile/` | NBG Retail Mobile Banking App | Mobile (iOS/Android) |
| `retail-internet/` | NBG Retail Internet Banking | Web |
| `next-app/` | NBG Next App | Mobile |
| `business-mobile/` | NBG Business Mobile Banking | Mobile |
| `business-internet/` | NBG Business Internet Banking | Web |

### Screenshot Categories (retail-mobile example)

- `loans/`: Loan products and applications
- `cards/`: Card views and management
- `card-management/`: Card settings and controls
- `accounts/`: Account views and details
- `investments/`: Investment products
- `moneybox/`: Savings features
- `iris/`: IRIS payment flows
- `subscriptions/`: Subscription management
- `profile/`: User profile screens
- `notifications/`: Notification screens
- `onboarding/`: New user flows
- `sole-proprietorship/`: Business features

### Screenshot Rules

1. **Read the INDEX.md** in each product folder before selecting
2. **Match product to context**: if discussing Retail Mobile, use only retail-mobile screenshots
3. **One product per slide**: never mix products
4. **If no relevant screenshot exists**, use solid NBG Teal fill as placeholder

### Aspect Ratio Rules (Critical)

**Never stretch screenshots.** Strategy:

1. **Fit whole screenshot** inside placeholder, centered (preferred)
2. **Crop only as fallback**: if fit looks bad

**Never crop these products; always fit them:**

- `retail-mobile` (mobile UI would be cut off)
- `next-app` (mobile UI would be cut off)
- `business-mobile` (mobile UI would be cut off)

Crop allowed only for web products (`retail-internet`, `business-internet`) when coverage < 60%.

See `assets/screenshots/*/INDEX.md` for complete reference per product.

---

## Asset Selection Workflow

1. **Identify slide purpose**: what are you communicating?
2. **Choose asset type**:
   - Abstract concept → **Illustration**
   - Specific product feature → **Screenshot**
   - Supporting visual for text → **Icon**
   - Brand presence → **Logo**
3. **Read the INDEX.md** for that asset category
4. **Select specific asset** that matches content
5. **Insert with correct sizing**: preserve aspect ratio

---

## Quick Reference Table

| Need | Asset Type | Path |
|------|-----------|------|
| Payment flow icon | Icon | `icons/money/Mobile_Payments.png` |
| Security feature icon | Icon | `icons/security/Shield.png` |
| Mobile app screenshot | Screenshot | `screenshots/retail-mobile/*.png` |
| Next app feature | Screenshot | `screenshots/next-app/*.png` |
| NBG branding on a slide | Logo (the builder places it) | `nbg-logo-gr.png`, the Greek wordmark |
