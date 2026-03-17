# PRD: FY27 Planning Discussion — The Garage

## 1. Overview

**Product:** A browser-based slide presentation for the FY27 Planning Discussion meeting.
**Author:** Ady Mor-Biran
**Audience:** Jeff Ramos and leadership stakeholders
**Technology:** Single self-contained HTML file using Reveal.js v5.1.0 (loaded from CDN). All graphics are inline SVG — no external image files except the Garage logo (embedded as base64 PNG data URI).
**Slide count:** 11 slides total — 1 title, 3 category dividers, 7 content slides.

---

## 2. Design System

### 2.1 Color Palette (CSS Custom Properties)

```
--bg-primary:    #0a0e1a        (dark navy background)
--bg-card:       rgba(255,255,255,0.04)
--bg-card-hover: rgba(255,255,255,0.07)
--text-primary:  #f0f2f8        (near-white)
--text-secondary:#8b92a8        (muted blue-gray)
--text-muted:    #5a6178        (dimmer gray)
--teal:          #00d4aa        (category: Global Garage Sites)
--teal-dim:      rgba(0,212,170,0.15)
--teal-glow:     rgba(0,212,170,0.3)
--purple:        #a855f7        (category: Programs & Platforms)
--purple-dim:    rgba(168,85,247,0.15)
--purple-glow:   rgba(168,85,247,0.3)
--amber:         #f59e0b        (category: New Ideas)
--amber-dim:     rgba(245,158,11,0.15)
--amber-glow:    rgba(245,158,11,0.3)
```

### 2.2 Gradients
```
--gradient-teal:   linear-gradient(135deg, #00d4aa, #00b4d8)
--gradient-purple: linear-gradient(135deg, #a855f7, #6366f1)
--gradient-amber:  linear-gradient(135deg, #f59e0b, #ef4444)
```
Gradients are used on `.accent-teal`, `.accent-purple`, `.accent-amber` spans via `background-clip: text` for gradient text effect on key words in slide titles.

### 2.3 Typography

- **Font family:** 'Inter' (Google Fonts), fallback: -apple-system, BlinkMacSystemFont, sans-serif
- **Font weights used:** 300, 400, 500, 600, 700, 800, 900
- **Text alignment:** Left-aligned globally (`.reveal .slides { text-align: left }`)

| Element | Size | Weight | Color | Notes |
|---------|------|--------|-------|-------|
| h1 (title slide) | 2.2em | 800 | primary | Title slide only |
| h1 (content) | 1.8em | 700 | primary | |
| h2 | 1.05em | 700 | primary | line-height: 1.2 |
| h3 | 0.6em | 500 | secondary | line-height, margin-bottom: 0.5em |
| p, li | 0.52em | 400 | secondary | line-height: 1.5 |
| Card h4 | 0.52em | 600 | primary | |
| Card p, li | 0.44em | 400 | secondary | |
| Category badge | 0.4em | 600 | category color | uppercase, letter-spacing: 0.08em |
| Section label | 0.4em | 700 | category color | uppercase, letter-spacing: 0.06em |
| Metric pill label | 0.36em | 600 | muted | uppercase, letter-spacing: 0.06em |
| Metric pill value | 0.4em | 500 | primary | |
| Roadblocks h4 | 0.46em | 600 | #f87171 | |
| Roadblocks li | 0.4em | 400 | #fca5a5 | |

### 2.4 Component Styles

#### Category Badges
Pill-shaped badges at top of each content slide indicating category.
- Display: inline-flex, gap: 6px, padding: 4px 12px, border-radius: 20px
- Contains a 16×16 SVG icon + text
- Three variants:
  - `.cat-garage` — teal background/border/text, teal bullet dots
  - `.cat-programs` — purple background/border/text, purple bullet dots
  - `.cat-ideas` — amber background/border/text, amber bullet dots

#### Cards
- Background: `rgba(255,255,255,0.04)`, border: 1px solid `rgba(255,255,255,0.06)`
- Border-radius: 10px, padding: 12px 16px
- Hover: background changes to `rgba(255,255,255,0.07)`

#### Highlight Boxes
- Border-radius: 8px, padding: 10px 14px
- Left border: 3px solid category color
- Background: category dim color
- Three variants: `.highlight-box.teal`, `.highlight-box.purple`, `.highlight-box.amber`

#### Roadblocks Boxes
- Background: `rgba(239,68,68,0.06)`, border: 1px solid `rgba(239,68,68,0.15)`
- Border-radius: 8px, padding: 10px 14px
- Header: red (#f87171), list items: light red (#fca5a5)
- Bullet dots: #f87171

#### Section Labels
- Uppercase text with a 16px × 2px colored bar before the text (via ::before pseudo-element)
- Font: 0.4em, weight 700, letter-spacing 0.06em
- Three color variants: teal, purple, amber
- Used for "What We Will Do (Strategy & Tactics)" and "Measures of Success" sub-headers

#### Metric Pills
- Flex row with wrapping, gap: 6px
- Each pill: card background, 1px border `rgba(255,255,255,0.08)`, border-radius: 6px
- padding: 6px 10px, flex: 1, min-width: 120px
- Label on top (muted, uppercase, small), value below (primary, medium weight)

#### Bullet Lists
- No default list-style; custom circular dots via `li::before`
- Dot: 5px × 5px circle, positioned absolute at left:0, top: 0.5em
- Dot color matches category class

### 2.5 Layout Classes

| Class | Description |
|-------|-------------|
| `.two-col` | 2-column grid, 1fr 1fr, gap: 20px |
| `.two-col-60-40` | 2-column grid, 3fr 2fr, gap: 20px |
| `.card-grid.cols-2` | 2-column card grid |
| `.card-grid.cols-3` | 3-column card grid |
| `.card-grid.cols-4` | 4-column card grid |
| `.flow-pipeline` | Flex row for pipeline steps |
| `.svg-container` | Flex, center justified, margin: 12px 0 |
| `.title-slide` | Centered, flex column, vertically centered |
| `.divider-slide` | Centered, flex column, vertically centered |

### 2.6 Responsive
At `max-width: 900px`:
- `.card-grid.cols-3` and `.cols-4` collapse to 2 columns
- `.two-col` and `.two-col-60-40` collapse to single column

---

## 3. Global Configuration

### 3.1 External Dependencies (CDN)
```
Reveal.js CSS:  https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.css
Reveal.js Theme: https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/theme/black.css
Reveal.js JS:   https://cdn.jsdelivr.net/npm/reveal.js@5.1.0/dist/reveal.js
Google Fonts:   https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap
```

### 3.2 Reveal.js Configuration
```javascript
Reveal.initialize({
  hash: true,
  slideNumber: 'c/t',        // current/total format
  width: 1280,
  height: 720,
  margin: 0.02,
  minScale: 0.1,
  maxScale: 3.0,
  transition: 'slide',
  transitionSpeed: 'default',
  backgroundTransition: 'fade',
  center: false,              // content is NOT vertically centered
  controls: true,
  controlsLayout: 'bottom-right',
  progress: true,             // progress bar at bottom
  overview: true,
});
```

### 3.3 Garage Logo Watermark
- Appears on **every slide** via CSS `::after` pseudo-element on `.reveal .slides section`
- Position: absolute, bottom: 8px, right: 12px
- Size: 100px × 25px
- Opacity: 0.45
- Image: The Garage horizontal white logo (`MSC_TheGarage_Logo_Horizontal_White_RGB.png`) embedded as base64 PNG data URI
- `pointer-events: none`, `z-index: 1000`
- `background-size: contain`, `background-repeat: no-repeat`, `background-position: right bottom`

### 3.4 Progress Bar
- Height: 3px
- Color: teal gradient (`var(--gradient-teal)`)

### 3.5 Slide Number
- Font: Inter, 14px, color: `var(--text-muted)`
- Format: "current/total"

---

## 4. Slide-by-Slide Specification

### Slide 1 of 11: TITLE SLIDE

- **Type:** Title slide (`.title-slide` class — centered layout)
- **SVG Icon:** 64×64 rounded square with teal-to-indigo gradient fill. Contains a house/garage outline in white strokes (roof, walls, door, horizontal line).
  - Gradient: `#00d4aa` → `#6366f1`
- **Title:** "FY27 Planning **Discussion**" — the word "Discussion" uses `.accent-teal` gradient text
- **Subtitle:** "The Garage"
- **Meta line:** "📅 March 17, 2026" and "👤 Ady Mor-Biran" separated by spacing

---

### Slide 2 of 11: DIVIDER — Global Garage Sites

- **Type:** Divider slide (`.divider-slide` — centered layout)
- **SVG Icon:** 80×80. Two concentric circles (outer solid, inner dashed) in teal. Four solid dots at cardinal positions (top, right, bottom, left, r=4). Two smaller dots at diagonal positions (r=2.5, opacity 0.6). Connecting lines between adjacent dots (opacity 0.3). Represents a global network.
- **Title:** "Global Garage Sites" — uses `.accent-teal` gradient text on entire h2
- **Subtitle:** "Outcomes 1 & 2"

---

### Slide 3 of 11: Global Garage Sites — Outcome 1

- **Category badge:** `cat-garage` (teal), icon: filled circle. Text: "Global Garage Sites · Outcome 1"
- **Title:** "Scale Reach + Add Depth → **Build Capability**" — "Build Capability" in `.accent-teal`
- **Subtitle (h3):** "Expand unique reach with depth — engineering-first"
- **Layout:** `.two-col` (2-column grid, equal width)

**Left Column:**
1. **Highlight box (teal):** "**Objective:** Increase unique reach across sites AND increase the depth layer — % of participants (especially engineers) who move from awareness → hands-on workflows → reuse."

2. **Section label (teal):** "What We Will Do (Strategy & Tactics)"

3. **SVG: Depth Ladder** (420×120, viewBox 0 0 420 120)
   - Title text "DEPTH LADDER" at top center in teal
   - 4 equal-width rounded rectangles side by side (95px wide, 90px tall) with increasing teal opacity
   - Each box has: emoji icon, label in teal bold, sub-label in gray
     - Box 1: 🔍 **Discover** / Awareness
     - Box 2: 🛠️ **Practice** / Hands-on
     - Box 3: 🏗️ **Build** / Capability
     - Box 4: 🔄 **Share-back** / Reuse
   - Teal arrows connecting boxes left to right

4. **Tactics box** (teal-themed, matching roadblocks sizing):
   - Header: "🧪 Tactics" in teal
   - "Use **Intelligence Lab playbook** as the 'depth accelerator': curriculum levels, hands-on rhythms, tool exposure"
   - "Define 'depth' in measurable terms: levels, repeat participation, reuse signals — consistently measurable across sites"

**Right Column:**
1. **Section label (teal):** "Measures of Success"

2. **SVG: Funnel** (220×140, viewBox 0 0 220 140)
   - 3-tier funnel (trapezoids narrowing downward) in increasing teal opacity
   - Tier labels centered in bold white:
     - Top: **REACH** (font-size 14, weight 700)
     - Middle: **DEPTH** (font-size 14, weight 700)
     - Bottom: **ENGINEERING** (font-size 12, weight 700, teal color)

3. **Metric pills row** (3 pills):
   - **Reach:** "% TAM engaged per site/region/global"
   - **Depth:** "Repeat participation rate, level completion, skill lift"
   - **Engineering KPI:** "Unique engineers served (explicit KPI)"

4. **Roadblocks box** (red-themed):
   - "Measuring 'depth' consistently across sites"
   - "Attribution: Garage impact vs. other factors"
   - "Measurement overhead (time + tooling burden)"
   - "Garage team's own depth of engineering skills"

---

### Slide 4 of 11: Global Garage Sites — Outcome 2

- **Category badge:** `cat-garage` (teal), icon: filled circle. Text: "Global Garage Sites · Outcome 2"
- **Title:** "Make Every Local Win **Instantly Reusable** Globally" — "Instantly Reusable" in `.accent-teal`
- **Subtitle (h3):** "Standardize what matters + local-to-global leverage"
- **Layout:** Single column

1. **Highlight box (teal):** "**Objective:** Increase reuse of proven motions and assets across sites while reducing overhead."

2. **Section label (teal):** "What We Will Do (Strategy & Tactics)"

3. **SVG: Conveyor Belt / 3-Stage Pipeline** (820×130, viewBox 0 0 820 130)
   - 3 large rounded rectangles (220px wide, 114px tall) with increasing teal opacity
   - Each box has: emoji, bold teal label, 3 gray detail lines
     - Box 1: 🧪 **LOCAL EXPERIMENT** / Site-level innovation / Proof of concept / Local team ownership
     - Box 2: 📦 **STANDARD BUNDLE** / 1-pager · Runbook · Metrics / Prompts · Agent configs / Reusable asset package
     - Box 3: 🌍 **GLOBAL REPLICATION** / Multi-site adoption / Scaled impact tracking / Cross-site learning loops
   - Teal arrows (stroke-width 2.5) connecting boxes
   - **AI star indicators** on Standard Bundle and Global Replication: teal 10-point star polygon + "AI" text label below the star, positioned top-right of each box

4. **3-column card grid** (margin-top: 10px, gap: 10px, align-items: stretch):

   **Card 1:** "🧑‍💼 Regional DRIs + Agentic GarageOps" (teal header)
   - Each major motion has a DRI owner
   - Packaging + publishing reuse assets
   - Agentic ops: intake, scheduling, follow-ups
   - KPI capture, dashboards & nudges

   **Card 2:** "📊 Measures of Success" (teal header)
   - Reuse rate: assets adopted by ≥2 sites/qtr
   - Time-to-replicate across sites
   - % programs with DRI + bundle
   - Ops automation: agentic workflows executed

   **Card 3:** "⚠️ Roadblocks" (red header #f87171)
   - Without DRIs, assets stay scattered
   - Over-standardization feels "HQ-driven"
   - Automation without shared standards fragments

   All three cards use: `padding: 8px 10px`, `display:flex; flex-direction:column`, matching `h4` styles (font-size 0.46em, margin: 0 0 6px, min-height: 1.4em, line-height: 1.4), and `ul` font-size: 0.9em.

---

### Slide 5 of 11: DIVIDER — Programs and Platforms

- **Type:** Divider slide (centered)
- **SVG Icon:** 80×80. Rounded rectangle border in purple. Contains a 2×2 grid of 4 small rounded squares inside, connected by faint lines. Represents a platform/grid system.
- **Title:** "Programs and Platforms" — uses `.accent-purple` gradient text
- **Subtitle:** "Global Programming · Outcomes 1 & 2"

---

### Slide 6 of 11: Programs & Platforms — Outcome 1

- **Category badge:** `cat-programs` (purple), icon: filled rounded rect. Text: "Programs and Platforms: Global Programming · Outcome 1"
- **Title:** "Innovation Studio: The **Workflow Backbone**" — "Workflow Backbone" in `.accent-purple`
- **Layout:** Single column

1. **Highlight box (purple):** "**Objective:** Make hacking and AI enablement a repeatable engine that produces measurable outcomes in real work."

2. **Section label (purple):** "What We Will Do (Strategy & Tactics)"

3. **SVG: Innovation Studio Pipeline** (780×115, viewBox 0 0 780 115)
   - Title: "INNOVATION STUDIO PIPELINE" centered at top in purple
   - **AI Enablement on-ramp:** A dashed-border rectangle at top-left containing "🎓 AI ENABLEMENT & SKILLING ON-RAMP" in light purple (#c084fc). A dashed curved arrow leads from it down into the CREATE step.
   - **6-step chevron ribbon:** Interlocking pointed chevron shapes (arrow-ribbon style, like a process flow) with increasing purple opacity:
     - **WORK** / Real problems
     - **CREATE** / AI-guided — has a purple sparkle star (SVG polygon) above it
     - **REFINE** / Iterate — has a purple sparkle star above it
     - **SUBMIT** / Artifacts
     - **EVALUATE** / Judging
     - **FOLLOW UP** / 30/60/120d
   - Sparkle stars are 10-point SVG polygons filled with #c084fc

4. **3-column card grid** (margin-top: 8px, gap: 8px):

   **Card 1 (purple):** "🤖 Features"
   - Business Value Finder — exec/sponsor routing
   - Create with AI — guided project onboarding
   - Context-grounded AI suggestions
   - Past project cloning/reuse
   - Pipeline tracking, reporting & dashboards

   **Card 2 (roadblocks, red):** "⚠️ Roadblocks"
   - Adoption inertia — teams default to familiar tools
   - Follow-through decay — post-hack drop-off
   - Data quality — need automated signals
   - Sponsor bandwidth — exec capacity limits

   **Card 3 (purple):** "📊 Measures of Success"
   - **Adoption:** % events on IS backbone
   - **Follow-through:** % projects at 30/60/120d
   - **Match efficacy:** sponsor → implementation
   - **Enablement:** AI outputs → work artifacts

---

### Slide 7 of 11: Programs & Platforms — Outcome 2

- **Category badge:** `cat-programs` (purple), icon: filled rounded rect. Text: "Programs and Platforms: Global Programming · Outcome 2"
- **Title:** "One Narrative, Many Proof Points — **Storytelling at Scale**" — "Storytelling at Scale" in `.accent-purple`
- **Layout:** 2-column grid (1fr 1fr, gap: 14px)

1. **Highlight box (purple):** "**Objective:** Increase perceived credibility and clarity internally and externally by pairing a consistent narrative with measurable outcomes."

2. **Section label (purple):** "What We Will Do (Strategy & Tactics)"

**Left Column:**
3. **SVG: Message House** (420×240, viewBox 0 0 420 240)
   - **Roof:** Purple triangle at top. Text inside: "Garage as Strategic Innovation" (white bold) + "Engine for the AI Era" (purple)
   - **3 Pillars:** Three equal-width rounded rectangles side by side, each with:
     - Pillar 1: 📈 **Reach + Depth** / Scale with substance / Engineering capability / (muted: Unique reach · Depth signals)
     - Pillar 2: 💡 **Impact** / Measurable outcomes / Data-backed proof / (muted: Follow-through · Value)
     - Pillar 3: 🔧 **Ecosystem** / Platform + tooling / Innovation Studio / (muted: Adoption · Reuse)
   - **Foundation bar:** Wide rectangle at bottom: "📐 Foundation: Metrics + Proof" / "Consistent measurement · Repeatable talk track · Data-backed storytelling"

**Right Column:**
4. **Card (purple):** "🎬 Amplification Tactics"
   - 1 core story + 3 proof pillars + repeatable talk track
   - Short video formats & curated highlights
   - Multi-platform distribution (internal + external)
   - Data-backed proof as backbone (reach, depth, impact)

5. **Card (purple):** "📊 Measures of Success"
   - **Reach:** narrative asset views, shares, attendance lift
   - **Reuse:** message asset adoption by sites
   - **Pull-through:** exec briefings & sponsorship asks

6. **Roadblocks box (red):**
   - Narrative fatigue — "yet another deck" unless proof is compelling
   - Inconsistent messaging — sites adapt story without fidelity
   - Attribution — hard to link narrative reach to behavior change
   - Exec attention scarcity — competing for leadership mindshare

---

### Slide 8 of 11: DIVIDER — New Ideas

- **Type:** Divider slide (centered)
- **SVG Icon:** 80×80. Light bulb shape: circle for bulb (r=20, teal stroke) + rectangular base below. Radiating lines (rays) around the bulb. All in amber.
- **Title:** "New Ideas" — uses `.accent-amber` gradient text
- **Subtitle:** "Three Strategic Proposals for FY27"

---

### Slide 9 of 11: New Ideas — Idea 1

- **Category badge:** `cat-ideas` (amber), icon: star shape. Text: "New Ideas · Idea 1"
- **Title:** "Frontier Sandbox + **Signal Engine**" — "Signal Engine" in `.accent-amber`
- **Subtitle (h3):** "Make safe frontier experimentation a first-class capability — convert learnings into product advantage"
- **Layout:** Single column

1. **Section label (amber):** "What We Will Do (Strategy & Tactics)"

2. **SVG: 4-Stage Pipeline** (720×120, viewBox 0 0 720 120)
   - 4 rounded rectangles (150px wide, 100px tall) with increasing amber opacity, connected by amber arrows
   - Each box has: emoji (font-size 24), bold amber label, 2 gray detail lines
     - Box 1: 🛡️ **SAFE ACCESS** / Controlled environment / Corp-compliant sandbox
     - Box 2: 🧪 **EXPERIMENT** / Frontier tools testing / Physical + remote labs
     - Box 3: 📊 **CAPTURE SIGNALS** / Tool trend radar / User insights & recs
     - Box 4: 🚀 **PRODUCT IMPACT** / Quarterly exec brief / Actionable improvements

3. **2-column card grid** (margin-top: 12px):

   **Card 1 (amber):** "🔬 Why This Is Strategic"
   - **Safe experimentation** when corp constraints block access to frontier tools
   - **Remote vision** expands reach beyond physical sites
   - **Signal capture** feeds product and process improvements company-wide

   **Card 2 (amber):** "🎯 What We Deliver"
   - Standard lab blueprint + operating rhythm
   - Signal pipeline: tool trend radar → user insights → recommendations
   - Quarterly exec signal brief
   - **Section label (amber):** "Measures of Success" (inside this card)
   - **Metric pills row (2 pills):**
     - **Adoption:** # orgs/teams, repeat participants
     - **Signal:** # actionable insights acted upon

---

### Slide 10 of 11: New Ideas — Idea 2

- **Category badge:** `cat-ideas` (amber), icon: star shape. Text: "New Ideas · Idea 2"
- **Title:** "Validation **as a Service**" — "as a Service" in `.accent-amber`
- **Layout:** 2-column grid (55fr 45fr, gap: 20px)

1. **Highlight box (amber):** "**Why it's strategic:** Builds value beyond hackathon winners. Moves the Garage toward a full innovation-management system."

**Left Column:**
2. **Section label (amber):** "What We Will Do (Strategy & Tactics)"

3. **SVG: Validation Funnel** (480×340, viewBox 0 0 480 340)
   - 4-tier funnel made of trapezoid shapes narrowing downward, with increasing amber opacity
   - Vertical "GARAGE SERVICE" label rotated -90° on the left edge in amber
   - Each tier has: centered bold title (font-size 16, white/amber) + subtitle (font-size 11, gray)
     - Tier 1 (widest): **ALL IDEAS SUBMITTED** / Hacks · Organic innovation
     - Tier 2: **VALIDATION SPRINT** / 2-4 weeks · Rubric · Review
     - Tier 3: **SPONSOR MATCHING** / Executive routing
     - Tier 4 (narrowest): **IMPACT** (amber color) / 30/60/120 day follow-up

**Right Column (flex column, gap: 12px, padding-top: 8px):**
4. **Card (amber):** "🔄 Service Model"
   - **Validation Sprint (2–4 wks):** rubric, prototype review, sponsor mapping
   - **Impact Follow-through:** 30/60/120 day checkpoints

5. **Card (amber):** "📊 Measures of Success"
   - % projects with follow-up data
   - Sponsor conversion rate
   - Implementation rate & time-to-impact

6. **Highlight box (amber):** "🔮 **Evolution:** Innovation Studio becomes a full **innovation-management system** — continuous intake, validation, routing & impact measurement — including the [Validation Navigator](link-to-excel) for structured progress tracking."
   - The Validation Navigator links to an Excel file

---

### Slide 11 of 11: New Ideas — Idea 3

- **Category badge:** `cat-ideas` (amber), icon: star shape. Text: "New Ideas · Idea 3"
- **Title:** "Garage Agent Factory **Offering**" — "Offering" in `.accent-amber`
- **Layout:** Single column

1. **Highlight box (amber):** "A Garage-led motion enabling employees to create repeatable, role-based agents/workflows (engineering, ops, HR, comms), treat them as reusable assets, and drive adoption."

2. **Highlight box (amber):** "**Why now:** Massive momentum around agent-building platforms. Agents are already transforming business operations — reducing cycle times, automating manual workflows, and unlocking productivity at scale. The Garage already spans agent creation and enablement — this formalizes it into a scalable offering with measurable business impact."

3. **Section label (amber):** "What We Will Do (Strategy & Tactics)"

4. **SVG: Factory Pipeline** (780×110, viewBox 0 0 780 110)
   - Outer container: dashed-border rounded rectangle encompassing all steps
   - 6 rounded rectangles inside, connected by amber arrows, with increasing amber opacity
   - Each box has: emoji (font-size 18), bold amber label (font-size 9), 2 gray detail lines (font-size 7)
     - Box 1: 🎓 **ENABLE** / Skilling & training / Agent-building 101
     - Box 2: 🗺️ **MAP NEEDS** / Role-based use cases / Workflow gap analysis
     - Box 3: 🏗️ **BUILD** / Agent creation / Guardrails & eval
     - Box 4: 📢 **PUBLISH** / Catalog & exposure / Adoption kits
     - Box 5: 🚀 **ADOPT** / Org rollout / Drive usage
     - Box 6: 🔄 **ITERATE** / Feedback / Improve

5. **2-column card grid** (margin-top: 6px, gap: 8px):

   **Card 1 (amber):** "📦 What We Deliver"
   - Agent-building enablement & skilling programs
   - Role-based needs mapping (eng, ops, HR, comms)
   - Catalog publishing, exposure & adoption kits
   - Guardrails & evaluation frameworks

   **Card 2 (amber):** "📊 Measures of Success"
   - **# agents created** & published to catalog
   - **Weekly active usage** & reuse across teams
   - **Time saved** / cycle time improvements
   - **Satisfaction (SAT)** from agent consumers

---

## 5. Slide Order & Navigation

| # | Type | Title | Category Color |
|---|------|-------|---------------|
| 1 | Title | FY27 Planning Discussion | — |
| 2 | Divider | Global Garage Sites | Teal |
| 3 | Content | Scale Reach + Add Depth → Build Capability | Teal |
| 4 | Content | Make Every Local Win Instantly Reusable Globally | Teal |
| 5 | Divider | Programs and Platforms | Purple |
| 6 | Content | Innovation Studio: The Workflow Backbone | Purple |
| 7 | Content | One Narrative, Many Proof Points — Storytelling at Scale | Purple |
| 8 | Divider | New Ideas | Amber |
| 9 | Content | Frontier Sandbox + Signal Engine | Amber |
| 10 | Content | Validation as a Service | Amber |
| 11 | Content | Garage Agent Factory Offering | Amber |

**Navigation:** Arrow keys or click. Slide transitions: 'slide' type at default speed. Background transitions: 'fade'. Hash-based URLs enabled.

---

## 6. SVG Graphics Catalog

### 6.1 Title Slide Icon
- **Slide:** 1 (Title)
- **Metaphor:** Garage building
- **Size:** 64×64
- **Elements:** Gradient-filled rounded square (teal→indigo), white stroke house outline with roof, walls, door, horizontal line

### 6.2 Global Network Icon
- **Slide:** 2 (Divider)
- **Metaphor:** Global network of interconnected Garage sites
- **Size:** 80×80
- **Elements:** Two concentric teal circles (outer solid, inner dashed), 4 dots at cardinal positions, 2 smaller dots at diagonals, connecting lines

### 6.3 Depth Ladder
- **Slide:** 3 (Outcome 1)
- **Metaphor:** Progressive engagement model from awareness to reuse
- **Size:** 420×120
- **Elements:** Title "DEPTH LADDER", 4 boxes (Discover→Practice→Build→Share-back), connecting arrows, emoji icons

### 6.4 Reach-Depth-Engineering Funnel
- **Slide:** 3 (Outcome 1)
- **Metaphor:** Narrowing funnel from broad reach to deep engineering impact
- **Size:** 220×140
- **Elements:** 3 trapezoids narrowing downward (REACH→DEPTH→ENGINEERING)

### 6.5 Conveyor Belt / Local-to-Global Pipeline
- **Slide:** 4 (Outcome 2)
- **Metaphor:** Local experiments becoming globally replicated standards
- **Size:** 820×130
- **Elements:** 3 large boxes (Local Experiment→Standard Bundle→Global Replication), arrows, AI star indicators on boxes 2 and 3

### 6.6 Platform Grid Icon
- **Slide:** 5 (Divider)
- **Metaphor:** Interconnected platform modules
- **Size:** 80×80
- **Elements:** Rounded rect border, 2×2 grid of small squares, connecting lines

### 6.7 Innovation Studio Pipeline
- **Slide:** 6 (Outcome 1)
- **Metaphor:** End-to-end innovation workflow from real work to follow-up
- **Size:** 780×115
- **Elements:** Title "INNOVATION STUDIO PIPELINE", AI Enablement on-ramp (dashed box + curved arrow), 6 interlocking chevron shapes (WORK→CREATE→REFINE→SUBMIT→EVALUATE→FOLLOW UP), sparkle stars on CREATE and REFINE

### 6.8 Message House
- **Slide:** 7 (Outcome 2)
- **Metaphor:** Structured messaging framework with narrative roof, proof pillars, and measurement foundation
- **Size:** 420×240
- **Elements:** Triangle roof ("Garage as Strategic Innovation Engine for the AI Era"), 3 pillar rectangles (Reach+Depth, Impact, Ecosystem), foundation bar (Metrics + Proof)

### 6.9 Light Bulb Icon
- **Slide:** 8 (Divider)
- **Metaphor:** New ideas / innovation
- **Size:** 80×80
- **Elements:** Circle (bulb), rectangular base, radiating lines, all in amber

### 6.10 Frontier Sandbox Pipeline
- **Slide:** 9 (Idea 1)
- **Metaphor:** Safe experimentation through to product impact
- **Size:** 720×120
- **Elements:** 4 boxes (Safe Access→Experiment→Capture Signals→Product Impact), arrows, larger emojis (font-size 24)

### 6.11 Validation Funnel
- **Slide:** 10 (Idea 2)
- **Metaphor:** Innovation ideas narrowing through validation stages to impact
- **Size:** 480×340
- **Elements:** 4-tier trapezoid funnel (All Ideas→Validation Sprint→Sponsor Matching→Impact), vertical "GARAGE SERVICE" label on left

### 6.12 Agent Factory Pipeline
- **Slide:** 11 (Idea 3)
- **Metaphor:** End-to-end agent creation lifecycle
- **Size:** 780×110
- **Elements:** Dashed outer container, 6 boxes (Enable→Map Needs→Build→Publish→Adopt→Iterate), arrows

---

## 7. Interaction & Behavior

- **Navigation:** Left/right arrow keys, click, or on-screen controls (bottom-right)
- **Scaling:** Slides scale responsively between minScale 0.1 and maxScale 3.0 to fit any browser window
- **Card hover:** Background lightens from 4% white to 7% white opacity
- **Progress bar:** 3px bar at bottom of viewport, teal gradient fill, shows presentation progress
- **Slide numbers:** Displayed as "current/total" (e.g., "3/11")
- **Overview mode:** Available (press ESC or O) to see all slides in a grid
- **Hash URLs:** Each slide gets a URL fragment for direct linking
- **Overflow:** `overflow: hidden` on all sections — content that doesn't fit is clipped (slides designed to fit 1280×720)

---

## 8. Content Structure Pattern

Every content slide follows this general pattern (with variations):
1. **Category badge** at top (pill shape with icon + category text)
2. **Title (h2)** with one or two words in gradient accent color
3. **Subtitle (h3)** — brief description (optional)
4. **Highlight box** — objective or strategic context
5. **Section label** — "What We Will Do (Strategy & Tactics)"
6. **SVG graphic** — visual metaphor for the strategy
7. **Cards/Grid** containing:
   - Tactics / What We Deliver
   - Measures of Success
   - Roadblocks (red-themed)
8. **Garage logo watermark** — bottom-right on every slide (automatic via CSS)

---

## 9. Key Design Principles

1. **Dark theme** — deep navy background (#0a0e1a) with high-contrast text
2. **Color-coded categories** — consistent teal/purple/amber throughout
3. **SVG-first graphics** — all visuals are inline SVG, no raster images (except logo)
4. **Compact layout** — designed to fit all content within 1280×720 without scrolling
5. **Self-contained** — single HTML file with all CSS inline, SVGs inline, logo base64-encoded; only external dependencies are CDN-loaded Reveal.js and Google Fonts
6. **Professional but distinctive** — gradient accents, subtle glows, clean typography create a modern tech aesthetic
