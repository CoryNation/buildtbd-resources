# The Sensory Gate

**A web design specification for neurodivergent users and users with sensory sensitivities — and therefore for everyone.**

---

## Document control

| Field | Value |
| --- | --- |
| Version | **0.1.0** (Draft for public comment) |
| Date | 2026-07-27 |
| Publisher | Build TBD (buildtbd.com) |
| Status | Public draft. Feedback is invited via buildtbd.com. |
| Canonical location | buildtbd.com/resources · versioned on GitHub |

### Versioning policy (semver)

- **MAJOR** — a requirement is removed or weakened, or the meaning of a conformance claim changes.
- **MINOR** — new parameters are added, or a parameter changes tier.
- **PATCH** — editorial changes only; no requirement or tier changes.

Every numeric threshold in this specification carries a provenance tag: **[evidence]** (traceable to a published study or standard) or **[judgment]** (a stated engineering choice, scheduled for validation). Changing a [judgment] number is a MINOR change with migration notes; changing an [evidence] number requires citing the new evidence.

### Changelog

| Version | Date | Notes |
| --- | --- | --- |
| 0.1.0 | 2026-07-27 | Initial public draft from 8-lens roundtable. |

---

## Disclaimers

Read this section before applying the specification.

- **Not medical advice.** This document describes design practices. It does not diagnose, treat, or make claims about any medical condition. Individual sensitivities vary; nothing here replaces the judgment of affected users or their clinicians.
- **Not legal or regulatory compliance advice.** Conformance with this specification does **not** establish, certify, or replace conformance with WCAG 2.x, EN 301 549, the Americans with Disabilities Act, the European Accessibility Act, or any other law, regulation, or standard. The Sensory Gate is designed to **complement and exceed** those baselines, not to substitute for them. Obtain qualified legal advice for compliance questions.
- **Provided as-is.** This specification is provided without warranty of any kind, express or implied, including fitness for a particular purpose. The publisher accepts no liability for outcomes of applying or misapplying it.
- **Trademarks.** All trademarks, product names, and standards names referenced here belong to their respective owners. References to third-party tools and standards are descriptive, not endorsements in either direction.

---

## License and use

*This section states the publisher's intended terms of use.*

- **Free for individuals, nonprofits, and education.** You may read, apply, and share this specification for personal, nonprofit, and educational use at no cost, with attribution: **"Sensory Gate — Build TBD, buildtbd.com."**
- **Commercial use requires a license.** Commercial or corporate adoption, certification programs, incorporation into paid products or services, and redistribution in commercial contexts require a license from Build TBD. Contact via buildtbd.com.
- Quoting short excerpts with attribution (reviews, commentary, standards discussion) is welcome in any context.

---

## 1. The thesis: everyone pays the sensory tax

Every interface levies a tax before it delivers any value. A carousel rotates and steals the sentence you were reading. A toast slides in and your eyes go to it whether you want them to or not. A page renders in blinding white before the dark theme loads. A form forgets what you typed and asks again. None of these are billed to you, but you pay for all of them — in working memory, in re-orientation, in low-grade fatigue you blame on yourself at the end of the day.

For autistic users, and for people with ADHD, vestibular disorders, migraine, misophonia, dyslexia, or anxiety, this tax is not a background cost. Peripheral motion detection is pre-attentive: no human visual system can opt out of noticing movement. Unexpected sound cannot be looked away from. Scroll-linked animation decouples what the eyes report from what the inner ear predicts — the textbook trigger for motion sickness, in a population larger than designers assume (vestibular dysfunction affects roughly 35% of US adults over 40). For these users, the patterns the industry calls "engagement" are a denial of access. For everyone else, the same patterns are an invisible surcharge collected as eye strain, lost focus, abandoned tasks, and the vague sense that the web is exhausting.

The evidence keeps converging on one point: **what is good for people with sensory sensitivities is good for everybody.** Auto-rotating carousels get roughly 1% interaction and were failing commercially long before anyone measured their sensory cost. Loudness jumps in broadcast produced enough complaints from the general public to force actual legislation. The majority of social video is now watched muted with captions on. Users are already voting for a calmer web with their mute buttons, their ad blockers, and their back buttons. This specification writes that vote down as acceptance criteria.

WCAG 2.2 and the COGA guidance are the floor here, not the ceiling. WCAG permits three seconds of autoplaying audio and five seconds of unrequested motion; the sensory tax is charged from frame one. The Sensory Gate names the deltas, sets them as bounded, machine-checkable budgets, and puts a human with sensory-sensitivity lived experience or training at the gate.

---

## 2. How this specification was made

This draft was produced by an eight-lens AI roundtable: eight independently prompted expert positions (motion and vestibular safety; visual and typographic load; cognitive load and language; interaction mechanics; sound and media; attention and interruption; standards mapping; measurement and governance) authored parameters in isolation, then a second adversarial round in which each lens challenged, corrected, and re-tiered the others. Where the cross-advise round found contradictions — and it found many, including three different autoplay floors and three different layout-shift budgets — the resolutions proposed in that round were applied. The synthesis was performed under human editorial control: the human is the gate, for this document as for the interfaces it governs. AI drafted; a human decided what ships. Errors that remain are editorial, and the draft status is genuine — public comment is expected to change it.

---

## 3. Conformance model

### 3.1 Three tiers

| Tier | Name | Meaning |
| --- | --- | --- |
| **SG-Floor** | The Floor | Non-negotiable. Shipping below this fails the Gate. Reserved for requirements that are fully automatable with tooling that exists today, deterministic under the reference harness, and either unwaivable or waivable only for 90 days. |
| **SG-Target** | **Sensory Gate Pass** | The tier this specification exists to define. Automated checks plus a recorded human sensory review. This is the claimable conformance mark. |
| **SG-Plus** | Exemplary | Everything in Target, plus external audit of the gate pipeline and moderated testing with paid neurodivergent participants. |

Tiers apply **per parameter**. A parameter may state escalating thresholds (a Floor clause and a stricter Target clause); each clause binds at its own tier. **Conformance is claimed at the lowest fully satisfied tier**: one Floor failure means no claim at all; a product meeting every Floor parameter and 95% of Target parameters may claim SG-Floor only, until the remainder passes.

### 3.2 Claim arithmetic

- **SG-Floor claim** — 100% of Floor checks pass on 100% of covered routes; zero active waivers on unwaivable check IDs.
- **SG-Target claim ("Sensory Gate Pass")** — Floor claim, plus ≥95% of Target checks passing, active waivers within the declared budget and none older than 90 days, plus a recorded human sensory review (3.3).
- **SG-Plus claim** — Target claim, plus annual external audit artifacts and neurodivergent user-testing sessions (SG-GOV-14).

Claims are **route-scoped**: every claim states its coverage (site, route set, template archetypes) via the scope declaration (SG-STD-09). WCAG's page-level conformance model does not fit per-component budgets; the Gate's answer is scoped claims with the coverage rule printed on the badge.

### 3.3 The human sign-off requirement (governed autonomy)

A designated human reviewer — with sensory-sensitivity lived experience or documented training — approves every motion or media change before it ships. Automated systems and AI agents run the checks, propose fixes, and draft the reports; they may never approve their own motion, author or approve a waiver, or publish a conformance claim. On any failure or any new sensory surface, the agent's terminal action is halt-and-escalate. **The system runs the loop; the human is the gate.**

---

## 4. The parameters

Notation: each parameter lists **Requirement** (with thresholds), **Why** (who it protects and how everyone benefits), **Verify** (human and/or machine check), **Tier**, and **Refs**. Shared numeric values live in the constants registry (SG-STD-08); the values printed here are the registry values as of 0.1.0.

---

### 4.1 Motion & vestibular safety (SG-MOT)

The governing rule: the resting state of every screen is fully static. Motion is an opt-in enhancement layered on a complete zero-motion experience. Nothing moves unless the user just caused it; nothing moves longer than 400 ms; nothing moves twice; nothing ever flashes.

#### SG-MOT-01 · Reduced-motion-first architecture
**Requirement.** The zero-motion build is the canonical build. Every animation, transition, and moving asset is gated behind a single choke point (motion tokens plus one media-query/data-attribute check). Under `prefers-reduced-motion: reduce`, the running animation count is zero except opacity/color fades ≤200 ms and determinate progress fills. Absence of the OS signal is treated as **unknown, not consent**: looping motion and motion >5 s additionally require explicit in-page opt-in. No component ships its own ungated animation.
**Why.** Retrofitting reduced motion produces gaps — one missed carousel undoes the whole site. Vestibular and autistic users get a guaranteed-safe experience; every user gets a site that fully works with the animation layer off, and any CSS bug fails to stillness rather than to strobe.
**Verify.** Emulate reduced motion; after load and each route change assert `document.getAnimations()` contains only opacity/color entries ≤200 ms and no media element is advancing frames. Static coverage check per SG-GOV-05.
**Tier.** Floor · **Refs.** WCAG 2.3.3 (AAA); CSS Media Queries L5; Val Head (A List Apart 2015); Craig (WebKit 2017).

#### SG-MOT-02 · Zero autoplay of moving media
**Requirement.** No video, GIF, animated WebP/APNG/AVIF, Lottie, or canvas loop plays without explicit user activation on that element — **muted autoplay included**. Ambient/background video renders as a static poster; animated images render first-frame-only until clicked. Migration only: a time-boxed waiver (≤90 days, named owner, per SG-GOV-08) may permit muted autoplay meeting all five legacy conditions (reduced-motion never set; content not decoration; pause control ≥44 px reachable before the video in tab order; loop ≤1; ≤1 moving element on screen). A waiver is recorded debt, never a passing state.
**Why.** Muted does not mean still: peripheral motion capture is visual. A pause control still charges the tax before it can be found. Autoplaying motion measurably degrades reading comprehension for all users and can end the session for motion-sensitive users. This is the crispest beyond-compliance delta in the spec: WCAG permits 5 s plus a pause control; the Gate permits zero.
**Verify.** No `autoplay` attribute anywhere; instrument `HTMLMediaElement.play()` and fail any call before a user gesture; byte-sniff initial payload for multi-frame images without click-to-play wrappers; assert no rAF-driven canvas loop at idle.
**Tier.** Floor · **Refs.** WCAG 2.2.2 (A, exceeded); 1.4.2 (A, exceeded); Runyon carousel telemetry; NN/g.

#### SG-MOT-03 · Flash and strobe: zero tolerance
**Requirement.** No content — video, CSS, canvas, JS — flashes more than 3 times per second in any 1 s window, at **any** size (WCAG 2.3.2 AAA adopted without area carve-outs). No red flashing at any rate. Additionally: no element larger than 5% of the viewport oscillates luminance by more than 10% at any frequency above 1 Hz [judgment]. No blinking or pulsing attention effects at any frequency outside the text caret.
**Why.** Flash is the one web pattern that causes acute physical harm (photosensitive seizure); sub-threshold flicker still drives migraine and eye strain in the general population. There is no product justification that survives the trade-off. This check is unwaivable.
**Verify.** Per SG-GOV-03: frame-luminance-delta analysis against the WCAG general-flash and red-flash definitions on all video assets (native frame rate, at ingest) and on ≥60 fps captures of key pages; CSS lint flags keyframes oscillating opacity/background above 1 Hz.
**Tier.** Floor (unwaivable) · **Refs.** WCAG 2.3.1/2.3.2; Harding & Jeavons; ISO 9241-391:2016; Trace Center PEAT methodology.

#### SG-MOT-04 · Scroll integrity
**Requirement.** The ban, precisely: (a) no `preventDefault` on wheel/touchmove at window/document; (b) no scroll-linked transforms at any rate other than 0 or 1; (c) no block-axis `scroll-snap-type: mandatory` on full-viewport sections; (d) no programmatic scrolling not caused by an explicit user navigation, and instant (`behavior: auto`) under reduced motion. Explicitly allowed: proximity snap, inline-axis snap inside user-stepped components, `scroll-padding`/`scroll-margin` offsets, sticky headers.
**Why.** Parallax and scroll-jacking decouple visual motion from the vestibular prediction of self-motion — the same mechanism as car sickness, and the most-cited trigger in vestibular literature on web use. Scroll is the user's throttle for how fast content enters the senses; seizing it removes the primary self-regulation control.
**Verify.** `scrollBy(0, 500)` with no anchor active and snap containers excluded: assert scrollY delta = 500 within one frame; assert no non-passive wheel/touchmove listener prevents default; sample fixed landmarks' transforms during scroll.
**Tier.** Floor · **Refs.** VeDA guidance; Val Head 2015; WCAG 3.2.5 (AAA, operationalized).

#### SG-MOT-05 · Auto-advancing content ban
**Requirement.** No content region changes, rotates, scrolls, or cycles without user interaction: auto-rotating carousels, news tickers, logo marquees, auto-cycling testimonials are banned outright — not "pausable," absent. User-stepped carousels require visible prev/next buttons ≥44 px, keyboard-operable per the ARIA APG carousel pattern, with swipe as optional enhancement and slide changes announced via `aria-live="polite"` set to off by default.
**Why.** The thesis in one parameter: auto-rotation combines motion, interruption, and mid-read content theft; Notre Dame telemetry shows ~1% of visitors interact at all, 84–89% of those clicks on slide one. Everyone pays; nobody benefits.
**Verify.** MutationObserver plus per-frame pixel sampling over 15 s post-load idle: zero visible mutations outside registered exemptions; static scan for carousel autoplay configs (`data-bs-ride`, swiper `autoplay`, interval timers near slide logic).
**Tier.** Floor · **Refs.** WCAG 2.2.2 (exceeded); Runyon; NN/g auto-forwarding research.

#### SG-MOT-06 · Modern motion primitives under the same law
**Requirement.** `animation-timeline: scroll()/view()` and JS `ScrollTimeline` are banned, with one carve-out: a reading-progress indicator ≤4 px tall animating scaleX/opacity only. View Transitions: `::view-transition` rules live inside `@media (prefers-reduced-motion: no-preference)`; under reduced motion navigation is a cut or ≤200 ms opacity fade; default transitions are crossfade-only ≤250 ms; shared-element morphs obey the displacement cap and concurrency budget. Decorative transforms must not be a function of pointer position or device orientation (tilt/cursor parallax banned; `deviceorientation` features require the WCAG 2.5.4 alternative and disable).
**Why.** New platform primitives make scroll-linked and sensor-linked motion trivial to ship and invisible to runtime crawls that only sample scroll events. Closing them by lint keeps the floor enforceable as the platform evolves.
**Verify.** Static CSS/bundle lint for the named primitives; dispatch synthetic mousemove/deviceorientation at idle and assert zero transform mutations; framebuffer-hash sampling of every canvas/WebGL/media region at 500 ms intervals during the idle-stillness window (paint-activity probe).
**Tier.** Floor · **Refs.** WCAG 2.3.3, 2.5.4; CSS Scroll-driven Animations; View Transitions API.

#### SG-MOT-07 · Idle stillness
**Requirement.** Five seconds after the last user input, the rendered page is pixel-static: no looping backgrounds, particle fields, animated gradients, cursor followers, wiggling badges, pulsing dots, or blinking elements. Exemptions: text caret, active determinate progress indicator, and **active user-initiated media regions** (media flagged in the handler of a trusted gesture, cleared on pause/end — flash analysis still applies inside them). All exemptions live in the sensory manifest (SG-GOV-06).
**Why.** Peripheral motion detection is pre-attentive; every ambient loop is a recurring involuntary interrupt. Autistic and ADHD users report ambient motion as the primary reason pages feel "loud"; neurotypical users experience it as unexplained fatigue during long-form reading.
**Verify.** The canonical stillness probe: 30 s idle; screenshots at t+2 s, t+15 s, t+30 s with MutationObserver throughout; perceptual pixel diff = 0 outside registered exemption bounding boxes. Run in default and calm modes. Windows are [judgment].
**Tier.** Target · **Refs.** Sweller (extraneous load); COGA Objective "avoid distractions."

#### SG-MOT-08 · Animation duration and iteration budget
**Requirement.** User-triggered transitions: 100–250 ms micro-feedback; hard ceiling 400 ms for any single animation (500 ms only for full-view crossfades, bounded by SG-MOT-13). `animation-iteration-count: infinite` is forbidden except inside a manifest-listed loading indicator that resolves. No element animates more than once per triggering interaction; entrance animations never replay on scroll re-entry.
**Why.** Sub-400 ms motion reads as causality feedback — the legitimate job of motion; longer motion is spectacle the user waits through. Bounded iteration converts motion from an ambient property into a discrete, budgetable event.
**Verify.** CSS lint plus Web Animations API instrumentation: fail duration >400 ms, infinite iteration outside the allowlist, or any animation observed running twice without an intervening input.
**Tier.** Target · **Refs.** Constants registry; RAIL guidance.

#### SG-MOT-09 · Compositor-safe properties, bounded displacement
**Requirement.** Animate only `opacity` and `transform` (plus color/background-color for ≤200 ms state feedback). Layout properties (top/left/width/height/margin/font-size) never animate. Translation ≤100 px or 25% of the element's largest dimension, whichever is smaller; scale 0.97–1.05; rotation only in progress indicators.
**Why.** Layout animation causes reflow jank — stuttering motion that is worse vestibularly and slower for everyone. Displacement caps keep movement in the small-object, short-path zone the WCAG 2.3.3 research base identifies as low-risk, versus large-field motion that drives vection.
**Verify.** Static analysis of `@keyframes` and `transition-property` against the allowlist; compute per-animation max displacement from transform matrices; performance trace shows zero layout thrash during animation.
**Tier.** Target · **Refs.** WCAG 2.3.3 research base.

#### SG-MOT-10 · Concurrency budget: one motion, one cause
**Requirement.** At most one animated element (or one declared stagger group ≤5 elements, total choreography ≤400 ms, one trigger timestamp) runs at any instant, attributable to the user's immediately preceding action. Toast entrances are opacity-only fades and never stack simultaneous slide-ins.
**Why.** Motion communicates causality only when the eye can bind one movement to one action; simultaneous movements compete for the orienting reflex and become noise. One is the defensible countable line; there is no evidence base for two being safe and three not.
**Verify.** Sample `document.getAnimations()` per rAF during scripted flows: running count ≤1 (or one stagger group), every start within 500 ms of the last input.
**Tier.** Target · **Refs.** Constants registry; supersedes the round-1 "≤2 regions" figure.

#### SG-MOT-11 · Hover and focus feedback without displacement; menus open on command
**Requirement.** Hover/focus feedback limited to opacity, color, border, box-shadow, scale ≤1.05, completing ≤150 ms; the hovered element never moves siblings (zero hover CLS). Shadow feedback: spread ≤4 px, chroma ≤0.05; in dark themes shadows are darker than the surface (elevation reads as shadow, not glow). Menus open on click/Enter/tap as the primary mechanism; hover-open only as a redundant enhancement with ≥300 ms intent delay, full `:focus-within` parity, and WCAG 1.4.13 compliance (dismissible, hoverable, persistent).
**Why.** Hover motion fires involuntarily as the pointer transits the page; hover-only mechanisms are invisible to keyboard and touch. Displacement-free feedback still communicates interactivity — the actual goal — without the mouse-gauntlet effect.
**Verify.** Hover-sweep every interactive element: sibling rects byte-identical, scale ≤1.05, transition ≤150 ms, CLS 0; assert menus operable via click and keyboard with hover disabled.
**Tier.** Target · **Refs.** WCAG 1.4.13, 2.1.1.

#### SG-MOT-12 · Calm loading states
**Requirement.** No loading indicator for waits <400 ms (no spinner-flash). Determinate progress whenever knowable; indeterminate spinners ≤48 px, ≤1 rev/s, one per view. Skeleton screens: shimmer removed under reduced motion and calm mode; static placeholder blocks within ΔL* ≤6 of their surface and subject to the pattern-glare scan (SG-VIS-06). Content is never held at `opacity: 0` awaiting an entrance animation — with JS disabled or motion gated off, everything is visible immediately.
**Why.** Loading is the one legitimate home for repeating motion, so it must be rationed or it becomes the loophole. Opacity-0 gates make content availability contingent on the motion system — the exact inversion the Gate forbids. High-contrast stacked skeleton rows are literally the Wilkins grating.
**Verify.** Throttle a request to 300 ms — no indicator paints; at 2 s — exactly one indicator within budget; under reduced motion skeletons have no running animations; with JS disabled no content container computes `opacity: 0`.
**Tier.** Target · **Refs.** WCAG 2.3.3; Wilkins et al. 1984; RAIL.

#### SG-MOT-13 · Whole-field luminance transitions
**Requirement.** Full-viewport crossfades are permitted only when the mean background luminance of the two states differs by ΔL* ≤15 [judgment]; larger deltas transition through a stepped fade with an intermediate dwell. Any whole-field luminance step >ΔL* 30 is delivered as a 150–250 ms fade, never a single-frame cut, and never more than once per user action. Animated light↔dark polarity flips (theme switches, cross-theme route transitions) are never crossfaded — they cut instantly or fade through mid-gray.
**Why.** A 500 ms light-to-dark crossfade sweeps the entire retinal field through a large luminance delta — the white-flash jolt, slightly slower. Perceived flash severity scales with luminance delta; bounding the delta bounds the photic energy of every transition.
**Verify.** Sample mean luminance of first and last keyframe screenshots for every full-view transition; fail crossfades with ΔL* >15; assert theme toggles produce no animated polarity flip.
**Tier.** Target · **Refs.** Extends SG-VIS-03; WCAG 2.3 research base.

#### SG-MOT-14 · Motion is never the sole carrier of state
**Requirement.** Every state change retains a non-motion channel (persistent status text, `aria-live` announcement, or visible before/after anchor), especially under reduced motion. "State-continuity/orientation" is a legitimate manifest purpose: user-triggered, ≤250 ms, compositor-safe (transform/clip-path/opacity, never animated height), drawn from pre-approved templates (disclosure expand ≤250 ms, list-item exit fade ≤200 ms, focus-follow scroll) that do not require a fresh review cycle.
**Why.** "Reduce" must not mean "teleport and disorient": instant unmarked state changes force the user to re-diff the screen from memory. Animation aids comprehension only when it carries state-continuity information (Tversky et al. 2002) — that narrow case is admitted, bounded, and registered; decoration is not.
**Verify.** Under reduced-motion emulation, drive each state change and assert a persistent non-motion signal exists; manifest reconciliation confirms every orientation animation maps to a template entry.
**Tier.** Target · **Refs.** Tversky, Morrison & Bétrancourt 2002; COGA; resolves the motion/cognition boundary dispute.

---

### 4.2 Visual & typographic load (SG-VIS)

The governing rule: visual comfort is a band-limiting problem, not a maximization problem. Every parameter has a floor **and** a ceiling. Ceilings apply to the default rendering only and are void wherever the user has explicitly asked for more (`prefers-contrast: more`, `forced-colors: active`, user stylesheets) — user request always beats spec ceiling.

#### SG-VIS-01 · Contrast band for body text (floor and ceiling)
**Requirement.** Body text: APCA Lc ≥75 (dual-passed with WCAG 4.5:1; 7:1 per SC 1.4.6 at Target) **and** ≤ ~Lc 100 for sustained reading [judgment — engineering choice pending validation]. Design-target zone Lc 80–95; "higher is better" is explicitly rejected. Pure #000-on-#FFF body copy is banned in default rendering. Large/display text: Lc ≥60, never below SC 1.4.3 equivalents. Ceiling void under `prefers-contrast: more`, `forced-colors: active`, and user stylesheets.
**Why.** Insufficient contrast excludes low-vision readers; excessive contrast causes halation (glyph "glow") for readers with astigmatism (roughly a third of adults) and visual stress, and glare fatigue for everyone in long sessions. A band protects both populations. No published standard specifies any ceiling — this is a pure exceedance.
**Verify.** Walk every rendered text node, resolve effective fg/bg through alpha compositing, compute APCA Lc; assert the band in no-preference emulation only; separate "user preference wins" assertions in each override mode.
**Tier.** Target (floor side of the band is Floor via SG-STD-01) · **Refs.** WCAG 1.4.3/1.4.6; APCA (WCAG 3 draft); Wilkins visual-stress literature; Meares-Irlen.

#### SG-VIS-02 · No pure-white reading surfaces
**Requirement.** In light theme, no background surface ≥25% of the viewport is #FFFFFF or exceeds CIELAB L* 97. Reading surfaces sit at L* 92–96, ideally slightly warm (OKLCH hue 70–110, C 0.005–0.02). Void under explicit user requests for more contrast.
**Why.** A full-bleed white page at typical monitor brightness is a glare source — the most common trigger reported in visual-stress screening. Off-white costs nothing in brand terms and lowers luminance flux for every long-session user.
**Verify.** For each element ≥25% viewport area, convert computed background to CIELAB and assert L* ≤97; assert no surface design token resolves to `rgb(255,255,255)`.
**Tier.** Target · **Refs.** Irlen/Meares-Irlen literature; BDA Style Guide (off-white backgrounds).

#### SG-VIS-03 · Dark theme honored before first paint
**Requirement.** Floor: where a dark theme exists, it applies with zero white-frame flash — theme class/custom properties set via inline head script or server render, `<meta name="color-scheme">` declared; no navigation or load frame renders a light background in a dark session. Target: full dark parity — every route, content surface, and embedded widget renders correctly dark under `prefers-color-scheme: dark`.
**Why.** For photophobic and sensory-sensitive users a single white flash during navigation is a physical jolt; dark-preferring neurotypical users experience the same flash as irritation. Honoring the OS signal is the cheapest personalization available: the user already told you.
**Verify.** Emulate dark scheme; record paint frames on cold load and three route transitions; assert no frame's dominant background exceeds L* 40; assert theme CSS applies pre-paint, not post-hydration.
**Tier.** Floor (no white flash) / Target (full parity) · **Refs.** CSS Media Queries L5 `prefers-color-scheme`.

#### SG-VIS-04 · Dark surfaces are dark gray; dark-theme text is near-white
**Requirement.** Dark-theme base surfaces L* 8–18 (≈#121212–#232323), never #000000. Body text L* 85–93 (≈#D6D6D6–#ECECEC), never #FFFFFF, desaturated (OKLCH C ≤0.03). The Lc 75–100 band applies (APCA handles polarity natively). One canonical set of numbers, owned here; the standards chapter cross-references rather than restating.
**Why.** Pure white on pure black maximizes halation in dark adaptation — bright glyphs bloom against a dark surround, especially with astigmatism. Elevated grays also leave headroom for elevation cues without borders.
**Verify.** In dark emulation, assert surface and text L*/chroma bounds on all elements ≥25% viewport and on body text tokens.
**Tier.** Target · **Refs.** APCA; halation literature [judgment on exact caps].

#### SG-VIS-05 · Chroma budget by surface area, with a unified emphasis detector
**Requirement.** OKLCH chroma caps by element area: surfaces ≥10% of viewport C ≤0.04; components 1–10% C ≤0.09; high-chroma color (C >0.15) only on elements collectively ≤10% of viewport (buttons, links, icons, focus rings). Never two adjacent large near-complementary high-chroma surfaces. **Unified detector:** an element is "emphasized" iff its fill has OKLCH C >0.15 or its local contrast against surrounding surface exceeds Lc 60 over >1% of viewport — the same measured set feeds the attention lens's salience budget (SG-ATT-11). Brand exemption is the budget itself: ≤10% area and ≤2 emphasized elements; no separate carve-out.
**Why.** Large saturated fields drive visual-cortex activation and measured discomfort; saturation is an attention-capture weapon, and budgeting it returns salience to actual priorities. Everyone reads a calm page faster.
**Verify.** Parse rendered colors to OKLCH, bucket by viewport-area share, assert per-bucket caps; screenshot fallback: ≤10% of pixels exceed C 0.15.
**Tier.** Target · **Refs.** Fernandez & Wilkins 2008; COGA (make important things easy to find).

#### SG-VIS-06 · Pattern-glare ban (spatial-frequency triggers)
**Requirement.** No periodic high-contrast patterns — stripes, hairline grids, dot rasters, chevrons — in the ~2–8 cycles/degree band (≈8–30 px periods at desktop viewing) where alternating stops differ by more than ΔL* 25. Applies to decorative backgrounds, skeletons, and data-viz fills. Zebra striping: alternating row backgrounds within ΔL* ≤6; prefer borders/spacing for tables >25 rows. Enforcement split: the static lint (repeating gradients, SVG patterns, computed row styles) is Floor; the 2D-FFT full-page screenshot scan ships **report-only at Target** until calibrated against a published corpus, per the determinism rule.
**Why.** Gratings near 3 cpd are the canonical trigger for pattern glare, visual distortion, and migraine (Wilkins et al. 1984). WCAG has no success criterion for static spatial triggers — a true beyond-compliance rule with migraine-grade physical consequences, which justifies Floor placement for the deterministic half.
**Verify.** Static: fail any repeating-gradient/SVG `<pattern>` with stop-pair ΔL* >25 at 8–30 px period; assert zebra ΔL* ≤6 on structures >10 rows. Dynamic FFT: nightly, report-only, promotion criteria in the changelog.
**Tier.** Floor (static lint) / Target report-only (FFT) · **Refs.** Wilkins 1984 (Brain), 1995; Fernandez & Wilkins 2008.

#### SG-VIS-07 · Typographic base and spacing survival
**Requirement.** Body text ≥16 px (1 rem, root size untouched), line-height ≥1.5, paragraph spacing ≥1.5× font size, no negative letter-spacing. The page survives the SC 1.4.12 override set with zero clipping or overlap, reflows at 320 px/400% zoom without horizontal scrolling (SC 1.4.4/1.4.10), and never disables pinch zoom (no `user-scalable=no`, no `maximum-scale` <5).
**Why.** Crowded text raises effort for every reader and disproportionately punishes dyslexic and visually stressed readers. Spacing survival guarantees users who apply their own stylesheets are first-class — the mechanism of last resort for sensory self-defense.
**Verify.** Computed-style assertions; inject 1.4.12 overrides and assert no scroll overflow beyond 1 px tolerance; 320 px viewport assert `document.scrollWidth ≤320`; grep viewport meta.
**Tier.** Floor · **Refs.** WCAG 1.4.4, 1.4.10, 1.4.12; BDA Style Guide.

#### SG-VIS-08 · Measure: 45–75 characters per line
**Requirement.** Main-content text columns constrained to 45–75 ch (target 60–70 ch) via max-width in ch units; never full-viewport-width paragraphs on desktop.
**Why.** Long lines break return-sweep tracking — a specific failure point for visually stressed and attention-different readers and a subliminal fatigue tax on everyone (Dyson & Haselgrove 2001; Bringhurst).
**Verify.** At 1280 px viewport, for each content `<p>` assert clientWidth divided by the rendered width of "0" ≤75 (warn <45).
**Tier.** Target · **Refs.** WCAG 1.4.8 (AAA); Dyson & Haselgrove 2001; Bringhurst.

#### SG-VIS-09 · Alignment, case, and emphasis discipline
**Requirement.** Floor: `text-align: justify` prohibited everywhere; body copy start-aligned; all-caps limited to labels ≤3 words with letter-spacing ≥0.04 em — no all-caps sentences. Target: no italic/oblique runs longer than one sentence; emphasis via weight, with underline reserved for links; real text, never text baked into images (SC 1.4.5/1.4.9). (Consolidates the former "dyslexia-safe presentation" parameter; text-presentation mechanics live here once, at the stricter tier.)
**Why.** Justification creates rivers that disrupt saccade planning; all-caps and long italics destroy word shape (Bouma) — flagged by the BDA as primary dyslexia barriers, and measurably slower for typical readers too.
**Verify.** Assert no element computes `text-align: justify`; flag `text-transform: uppercase` on strings >3 words/24 chars; computed-style scan for italic run length; image-of-text detection in content regions.
**Tier.** Floor (Target for the italic/emphasis clauses) · **Refs.** WCAG 1.4.8, 1.4.5/1.4.9; BDA Style Guide.

#### SG-VIS-10 · Font selection: disambiguation and weight floor
**Requirement.** Body font passes the Il1 / 0O / rn-vs-m disambiguation test; humanist sans or low-modulation serif with generous x-height; font-weight ≥400 below 18 px (no hairline body text); ≤2 typeface families per page (plus monospace).
**Why.** Research found no magic "dyslexia font" — what matters is roman, low-modulation, adequately weighted, well-spaced type (Rello & Baeza-Yates 2013). Hairline weights fall below stroke reliability on real screens and force everyone to squint.
**Verify.** Assert computed weight ≥400 where size <18 px; render "Il1 0O rn m" offscreen and assert distinct glyph outlines; count families in use.
**Tier.** Target · **Refs.** Rello & Baeza-Yates 2013; Legge & Bigelow 2011.

#### SG-VIS-11 · Text never over texture; translucency discipline
**Requirement.** No text over photographs, gradients, or patterns without a solid or ≥85%-opacity scrim that itself passes the contrast band at the **worst pixel**, not the average. No text over `backdrop-filter: blur()` or translucent surfaces above scrollable/changing content (frosted glass under text is shifting luminance noise). Sticky/fixed chrome is opaque (Floor). Under `prefers-reduced-transparency: reduce`, all translucent surfaces render opaque (Target).
**Why.** Background texture is luminance noise injected at glyph edges — routinely "passing" average contrast while failing locally, and a compounding trigger for visual-stress readers. Translucency over motion is a motion source generated by a static element.
**Verify.** For text descending from background-image/gradient ancestors, assert an interposed layer with alpha ≥0.85 and minimum local Lc ≥75 by pixel sampling; flag text over `backdrop-filter` above scroll containers; emulate reduced-transparency and assert no translucent surfaces remain.
**Tier.** Floor (scrim, opaque sticky chrome) / Target (reduced-transparency query) · **Refs.** WCAG 1.4.3/1.4.11; CSS Media Queries L5.

#### SG-VIS-12 · Density and whitespace, scoped by template
**Requirement.** Prose/content templates: whitespace ≥30% of viewport at any scroll position [judgment], spacing on a ≥8 px scale, ≥24 px gutters between unrelated blocks, headings separated by ≥2× body line-height. Dense-app templates (dashboards, tables, inboxes) are governed by mechanics instead: the spacing scale, ≥24 px separation between **unrelated** groups, related data co-located within one viewport; the whitespace fraction is report-only there and governed by the ratchet (SG-GOV-11), not an absolute gate. Above the fold, constrain competing display sizes/weights — visual salience, not semantic heading depth (the heading outline follows content structure).
**Why.** Crowding raises search cost for everyone and is aversive enough to cause task abandonment for autistic and ADHD users — but density in service of comparison is cognitive support, not sensory load; forcing whitespace onto dashboards splits related data across screens, a working-memory round-trip that costs more than density does.
**Verify.** Screenshot segmentation at three scroll positions on prose templates; computed-style spacing assertions everywhere; template classification in the scope declaration.
**Tier.** Target · **Refs.** COGA (clear layout, whitespace); Cowan 2001; Gestalt proximity.

#### SG-VIS-13 · Dark-theme image and media luminance adaptation
**Requirement.** In dark mode, any image ≥10% of viewport renders with mean L* ≤75: art-directed dark variants (`<source media="(prefers-color-scheme: dark)">`) or automatic dimming (`filter: brightness(0.85–0.9)`) — except user-invoked lightbox/media regions. Content media is never force-filtered; an opt-in player-level "theater dim" control is the correct home for that.
**Why.** An unadapted white-background raster inside a dark theme is a glare panel that defeats the entire dark-parity promise; CSS-only checks miss it.
**Verify.** In dark emulation, compute mean L* of each rendered image region ≥10% viewport; assert ≤75 or a declared exemption.
**Tier.** Target · **Refs.** Extends SG-VIS-03/04.

#### SG-VIS-14 · Non-text surfaces: data visualization, icons, selection states
**Requirement.** Charts: categorical area fills OKLCH C ≤0.12 (C >0.15 reserved for line/point marks and single-series emphasis); gridlines at ΔL* ≤6 versus plot background; dense bar series checked against the 8–30 px pattern-glare band; never hue-only encoding (SC 1.4.1) and no saturated red/green as the sole categorical pair; data labels pass the body-text band. Icons: strokes ≥1.5 CSS px at rendered size; contrast ≥3:1 (SC 1.4.11) up to the same glare ceiling for large solid glyphs. `::selection` and `mark` highlights: C ≤0.12, selected text within Lc 75–100.
**Why.** Charts are where saturation floods and gratings re-enter through the back door; a dense gridline set is a periodic pattern. A saturated brand-colored selection turns every triple-click into a high-chroma flood over the text the user is trying to read.
**Verify.** Extend the color pipeline to SVG fills/strokes and `::cue`/`::selection` computed styles; run chart regions through the pattern-glare scan.
**Tier.** Target · **Refs.** WCAG 1.4.1, 1.4.11; Wilkins spatial-frequency literature.

---

### 4.3 Cognitive load & language (SG-COG)

The governing promise: the interface never surprises you, never makes you remember, and never makes you decode.

#### SG-COG-01 · Reading-level budget, correctly scoped
**Requirement.** Task-path strings (labels, instructions, errors, confirmations) and prose blocks ≥3 sentences on task paths: Flesch-Kincaid grade ≤9 (Floor) / ≤8 (Target); mean sentence ≤15 words, max 25; one qualification clause per sentence. Expert and long-form content (legal, medical, API docs) conforms via the SC 3.1.5 mechanism: a plain-language summary at the budget **before** the full text — summary presence, not full-text grade, is the automated check. Excluded from scoring: caption cue text, declared transcript regions, quoted speech (fidelity governs those; see SG-MED-04). Non-English locales require a registered metric (SG-STD-11) or the check runs report-only.
**Why.** Text above ~grade 9 forces re-reading — a working-memory round-trip. Dyslexic readers pay in decoding, ADHD readers in abandoned passages, everyone in speed and errors. Scoping keeps the gate honest: a floor the specification itself would fail is indefensible in print.
**Verify.** CI runs a readability scorer over extracted UI strings and qualifying prose; microcopy gates on the deterministic proxies (sentence length, banned-idiom lexicon) rather than FK, which is unreliable below ~100 words.
**Tier.** Floor (scoped) · **Refs.** WCAG 3.1.5 (AAA); ISO 24495-1:2023; PlainLanguage.gov.

#### SG-COG-02 · Literal microcopy: a label is an API contract
**Requirement.** Controls, errors, and system messages use literal verb+object language ("Save draft," "Delete 3 files," "Payment failed: card expired"). No idioms, metaphors, sarcasm, or mascot voice in task-path copy. The banned-idiom lexicon is a versioned spec-adjacent artifact with its own changelog; a lexicon bump is a MINOR spec event, and PRs gate against the lexicon version pinned in their spec reference.
**Why.** Autistic users process idiomatic language literally or at added cost; non-native speakers and hurried screen-reader users pay the same decode tax. A button's label must state its effect.
**Verify.** Lint the string catalog against the versioned lexicon; assert every button/link accessible name contains a literal verb or object describing its effect.
**Tier.** Target · **Refs.** COGA Objective 3.

#### SG-COG-03 · No context change without explicit activation
**Requirement.** Focus, hover, scroll, and input events never trigger navigation, submission, modal opening, focus moves, or content reordering (SC 3.2.1/3.2.2 as Floor, extended to 3.2.5). Banned: select menus navigating onchange, OTP auto-submit on last digit, scroll-depth or exit-intent modals, lists reordering under the cursor.
**Why.** Predictability is the substrate of a mental model. A surprise state change forces full re-orientation — an acute stressor for autistic and anxious users and a silent error source for everyone.
**Verify.** Dispatch focus/input/change/scroll across all interactive elements; assert URL unchanged, no dialog role appears, `activeElement` not scripted away, zero event-driven layout shift.
**Tier.** Floor · **Refs.** WCAG 3.2.1, 3.2.2, 3.2.5.

#### SG-COG-04 · The zero-recall rule: the interface remembers, not the user
**Requirement.** No step requires recalling information from a previous screen: confirmations restate what will happen and to what; verification steps display the masked target; data entered in-session is never re-requested (SC 3.3.7); all applicable fields carry autocomplete tokens (SC 1.3.5); paste is never blocked, including passwords and OTPs (SC 3.3.8). Session timeout data preservation per SC 2.2.6 — **with WCAG's own carve-outs explicit**: payment credentials, authentication secrets, and special-category data are excluded from preservation.
**Why.** Cross-screen recall is a direct draw against a ~4-chunk working-memory budget (Cowan 2001). Users with ADHD or memory impairment fail the step; everyone else succeeds slower and with transcription errors. The carve-out keeps the AAA adoption compatible with PCI-DSS and data-minimization law.
**Verify.** Walk each multi-step flow: confirmation text contains the operative values; valid autocomplete tokens present; no `onpaste` preventDefault anywhere; preservation tested on non-sensitive fields only.
**Tier.** Floor · **Refs.** WCAG 3.3.7, 1.3.5, 3.3.8, 2.2.6 (with its exceptions); COGA Objective 6; Cowan 2001.

#### SG-COG-05 · Choice budget and progressive disclosure
**Requirement.** Any decision point presents ≤5 primary options (≤7 absolute); the rest goes behind a labeled disclosure that expands without moving or hiding visible content, state remembered per user. Disclosure expansion is **instant by default**; a single user-triggered orientation transition ≤250 ms, compositor-safe, manifest-registered under purpose "orientation," is the only permitted animation (per SG-MOT-14).
**Why.** Decision time grows with the log of option count (Hick–Hyman); scanning cost grows linearly. For ADHD and autistic users trimmed choices are the difference between deciding and stalling.
**Verify.** Count primary-prominence actions per view region (fail >7, warn >5); assert expansion causes no layout shift above the trigger.
**Tier.** Target · **Refs.** Hick–Hyman law; COGA.

#### SG-COG-06 · No time pressure; generous, recoverable timeouts
**Requirement.** No task-path countdowns, ticking urgency banners, or expiring-offer timers (SC 2.2.3 held normative for core flows). Session timeouts warn ≥60 s before expiry, extend with one action (SC 2.2.1), preserve and restore entered data (per SG-COG-04's carve-outs). Security-mandated timeouts state reason and consequence in plain language, delivered without motion or sound. A countdown is intrinsically a once-per-second animation — attention capture disguised as information.
**Why.** Time pressure converts a cognitive task into a threat response; it degrades performance for everyone and is disabling for users who read, type, or decide slowly. It is also a recognized dark pattern.
**Verify.** Scan for interval-driven text mutation (~1 s countdown signature) on task paths; idle past timeout and assert warning, one-action extend, and state restoration.
**Tier.** Floor · **Refs.** WCAG 2.2.1, 2.2.3 (AAA promoted), 2.2.6; FTC dark-patterns report.

#### SG-COG-07 · Errors: what, why, how — next to the field
**Requirement.** Every error states what happened, why in literal terms, and the specific corrective action, in ≤2 sentences at ≤grade 8, adjacent to the field and linked via `aria-describedby`. Never blame the user ("invalid input" → "Enter the date as MM/DD/YYYY"). No error delivered only via a disappearing toast; the user's input is preserved.
**Why.** An error is the highest-load moment in a flow. Vague or ephemeral errors force diagnosis under stress; specific adjacent instruction converts recovery into a single low-load step for every user.
**Verify.** Submit invalid data; assert error text is described-by linked, persists until corrected, contains an imperative verb, passes the reading budget, and field values persist.
**Tier.** Floor · **Refs.** WCAG 3.3.1–3.3.3; COGA Objective 5.

#### SG-COG-08 · Reversibility over interrogation (undo over confirm)
**Requirement.** Destructive and consequential actions execute immediately and offer a visible undo affordance for ≥20 s or until dismissal/navigation (persistent for deletes) — no shrinking-ring countdown on the undo control. Multiple reversible actions coalesce into a single persistent undo region ("3 items deleted — Undo all"), exempt from the toast concurrency cap. Confirmation dialogs are reserved for the published irreversible taxonomy (payment, consent-of-record, send-to-third-party, legally mandated retention deletes), must name the object and consequence literally, and never use bare Yes/No or swapped buttons. Server-side soft-delete retention windows that make the undo promise real are SG-Plus infrastructure, stated as a prerequisite.
**Why.** Confirm dialogs train click-through and tax every action with fear of the irreversible; undo removes the hesitation tax that makes anxious and autistic users freeze before every click. (Merges the round-1 cognition and interaction parameters at one tier, with the closed taxonomy both lenses requested.)
**Verify.** Classify every mutation endpoint in a manifest as reversible/irreversible; test undo-restores-state for reversible ones; assert confirm dialogs name verb + object; assert `beforeunload` registers only behind a dirty-state flag.
**Tier.** Target (client pattern) / Plus (server-side retention) · **Refs.** WCAG 3.3.4/3.3.6; Nielsen heuristics 3 and 9; COGA Objective 5.

#### SG-COG-09 · Consistent identification and placement
**Requirement.** One label = one behavior everywhere: identical functions have identical names, icons, and positions (SC 3.2.4); navigation order fixed across pages (3.2.3); help entry point in the same place on every page (3.2.6). No synonym drift (Remove vs Delete vs Trash for one operation).
**Why.** A mental model is amortized learning — consistency lets one lesson pay for the whole product. Every inconsistency forces re-learning, which autistic users experience as broken trust and all users as slowness and misfires.
**Verify.** Crawl the app; build an (accessible name → effect) map; fail same-name-different-effect and same-effect-different-name; diff nav order and help position across routes.
**Tier.** Floor · **Refs.** WCAG 3.2.3, 3.2.4, 3.2.6.

#### SG-COG-10 · Visible task structure, safe backtracking, and cost disclosure
**Requirement.** Multi-step flows declare total steps and position ("Step 2 of 4") from step one, list step names in advance, and state estimated duration and prerequisites at entry ("About 3 minutes. You will need your policy number."). Back never loses entered data. No steps inserted dynamically without prior notice.
**Why.** Not knowing how long a task is, what it needs, or whether retreat is safe forces the user to model hidden system state — pure extraneous load and a documented abandonment driver. An unannounced extra step is a broken contract.
**Verify.** Enter each flow: assert the step indicator, duration/prerequisites metadata, back/forward value persistence, and final step count equal to the declared count; declared prerequisites equal the inputs actually demanded.
**Tier.** Target · **Refs.** COGA ("help users know what is needed").

#### SG-COG-11 · Scannable structure: front-loaded, chunked, honestly labeled
**Requirement.** Paragraphs ≤4 sentences/~80 words, key point first (BLUF); a descriptive heading at least every ~250 words; no skipped heading levels; headings and link texts specific enough to stand alone (no "Learn more," "Click here"); 3+ parallel items become a list. Heading-outline quality ("do the headings alone summarize the page?") is a human-review item at SG-Target, not a CI assertion.
**Why.** Users read in scanning patterns and use structure as external memory. Chunked, honestly labeled structure lets ADHD and dyslexic readers navigate by headings — and gives screen-reader and search users the identical benefit.
**Verify.** Heading-sequence validator; word count between headings; link-text blocklist; paragraph-length distribution. Judgment items route to the G2 review checklist.
**Tier.** Target · **Refs.** WCAG 2.4.6, 2.4.4/2.4.9; NN/g scanning research.

#### SG-COG-12 · Unambiguous numbers, dates, and abbreviations
**Requirement.** No ambiguous numeric date formats (MM/DD vs DD/MM) — spelled month or ISO 8601 only. Relative times ("3 days ago") expose the absolute timestamp in place (not hover-only); deadlines state their timezone. Abbreviations expand at first use per page or carry `<abbr title>`; task-path jargon is replaced or linked to a one-click inline glossary (SC 3.1.3/3.1.4).
**Why.** Numeric ambiguity is a literalism failure with real-world costs (missed deadlines, wrong bookings) that hits literal processors and international users first and everyone eventually.
**Verify.** Lint rendered text for ambiguous date regexes; assert `<time>` elements carry machine-readable datetimes with accessible absolute forms; scan for unexpanded initialisms outside a known-safe list.
**Tier.** Target · **Refs.** WCAG 3.1.3, 3.1.4; ISO 8601.

#### SG-COG-13 · Streaming and AI-generated text budget
**Requirement.** Token-by-token streaming never reflows or shifts already-rendered text; under reduced motion or calm mode, output renders at paragraph granularity or on completion (user-selectable "show when ready"); a pause/stop-generation control is always visible.
**Why.** Streaming text is animated text: it moves, it reflows, and it forces reading at the machine's pace — a pattern no prior standard anticipated.
**Verify.** Emulate reduced motion; assert response-region mutations occur at ≥paragraph boundaries with zero layout shift above the insertion point; assert a stop control exists.
**Tier.** Target · **Refs.** Extends SC 2.2.2 to generated content.

#### SG-COG-14 · Localization expansion survival
**Requirement.** Pseudo-locale builds (+40% string length) render with zero clipped or ellipsized control labels, error messages, or button text.
**Why.** Truncated translations ("Bestät…") silently destroy every literal-language and label guarantee in this specification, and nothing else tests for it.
**Verify.** Build with a pseudo-locale; assert no interactive element's label computes `text-overflow: ellipsis` or overflows its hit area.
**Tier.** Target · **Refs.** Supports SG-COG-02/07 across locales.

---

### 4.4 Navigation, focus & interaction (SG-INT)

The governing rule: the user owns the viewport, the scroll position, the focus point, and the history stack. The page may respond to those; it may never seize them.

#### SG-INT-01 · Stable navigation chrome
**Requirement.** Primary navigation appears in the same location, DOM order, and visual order on every route. No personalization-driven reordering, no items appearing/disappearing on scroll direction, no desktop hamburger when ≥5 items fit inline at 1280 px. Help/settings/search occupy fixed positions (SC 3.2.6).
**Why.** Consistent placement lets users navigate by spatial memory instead of visual search; auto-hiding nav additionally injects motion into every scroll.
**Verify.** Crawl routes; serialize the nav landmark (names, order, positions); assert identical order and <8 px positional drift; assert no scroll listener mutates nav visibility.
**Tier.** Floor · **Refs.** WCAG 3.2.3, 3.2.6; COGA Objective 3.

#### SG-INT-02 · Total keyboard operability; shortcut discipline
**Requirement.** Every interactive element reachable and operable by keyboard alone (SC 2.1.1); focus can always leave any component (2.1.2); tab order follows reading order (2.4.3); no `tabindex` >0; custom widgets implement the ARIA APG pattern for their role. Any single-character or modifier-free shortcut is focus-scoped, remappable, or disableable (SC 2.1.4), documented on a consistent help surface. Every core journey completes keyboard-only at 100%.
**Why.** Keyboard is the universal fallback modality — for motor disabilities, switch users, anyone whose pointer precision collapses under fatigue, and every automation agent. A keyboard trap is the interaction equivalent of a strobe.
**Verify.** Automated Tab-walk equating focus stops with the interactive-element set; Escape exits every composite widget; focus body and press single-key shortcuts, assert no effect; keyboard-only journey manifest at 100% completion.
**Tier.** Floor · **Refs.** WCAG 2.1.1, 2.1.2, 2.1.4, 2.4.3; ARIA APG.

#### SG-INT-03 · Focus visible, unobscured, and calm
**Requirement.** Floor (SC 2.4.7 + 2.4.11): every focusable element shows a visible indicator; `outline: none` only with an equal-or-stronger `:focus-visible` replacement; the focused element is never fully hidden by sticky chrome. Target (SC 2.4.13 + 2.4.12 + static): indicator ≥2 CSS px perimeter at ≥3:1 change contrast; **zero** occlusion, enforced via `scroll-padding` matching sticky chrome height; and the indicator is static — `animation-name: none`, no pulsing or glowing rings under any preference state.
**Why.** Losing the focus point forces a visual search of the whole viewport — the exact scanning behavior that exhausts overload-prone users. Keyboard, switch, and magnifier users live inside the indicator; animating it converts an accessibility feature into a persistent stressor no current standard forbids.
**Verify.** Tab-walk: per element assert indicator geometry, contrast, non-intersection with fixed/sticky rects, and `animation-name: none`; CSS audit for outline suppression without replacement.
**Tier.** Floor / Target ladder · **Refs.** WCAG 2.4.7, 2.4.11, 2.4.12, 2.4.13.

#### SG-INT-04 · Target size and spacing
**Requirement.** Floor: all targets ≥24×24 CSS px per SC 2.5.8 (its exemptions permitted — this is the legal AA baseline). Target: 24×24 with no exemptions used except inline text links; primary actions and all touch-context targets ≥44×44 (SC 2.5.5); ≥8 px gaps between adjacent targets in a cluster.
**Why.** Fitts's law is a tax everyone pays: small targets cost time and errors for all users and disproportionately punish tremor, touchscreens, and anxiety-driven rushing; mis-taps trigger unintended navigation — itself a sensory shock.
**Verify.** Scan every interactive element's hit area; compute pairwise gaps in clusters; emit violating selectors.
**Tier.** Floor / Target ladder · **Refs.** WCAG 2.5.8 (AA), 2.5.5 (AAA); Fitts's law.

#### SG-INT-05 · Gesture and drag alternatives; pointer cancellation; modality parity
**Requirement.** Every path-based gesture and drag has a single-pointer, single-click, keyboard-operable alternative (SC 2.5.1, 2.5.7); device-motion features have UI alternatives and a disable (2.5.4). No control activates on pointer-down; activation fires on up with the pointer inside the target, and sliding off aborts (exceeds 2.5.2); down-event exceptions live in the manifest. Every hover-revealed state is reachable on focus **and** on tap under `@media (hover: none)`; content-on-hover is dismissible, hoverable, persistent (1.4.13).
**Why.** Gestures are invisible, unlabeled motor choreography. Alternatives serve motor-impaired users first, then every desktop user, everyone with a cracked digitizer, and every agent driving the UI.
**Verify.** Enumerate gesture listeners against a gesture manifest of alternatives; dispatch down+leave+up-outside on every element, assert zero activations; emulate touch-only and assert every hover-revealed control is reachable.
**Tier.** Floor · **Refs.** WCAG 2.5.1, 2.5.2, 2.5.4, 2.5.7, 1.4.13.

#### SG-INT-06 · Scroll ownership; nested scroll; zoom integrity
**Requirement.** Cross-reference SG-MOT-04 for the scroll-integrity ban. Additionally: inner scroll containers never trap wheel/touch at their boundary on regular pages (`overscroll-behavior: contain` only inside open modals/drawers; `none` only on full-app canvases like maps); infinite scroll, where used at all, requires a "load more" alternative and a reachable footer; pinch zoom is never disabled (see SG-VIS-07).
**Why.** Scroll chaining failures and zoom disabling remove the user's two most basic self-regulation controls: pacing and magnification.
**Verify.** Dispatch wheel events at each scrollable subregion's boundary and assert document scroll advances; scroll-to-end asserts no unrequested tail fetch and a visible footer.
**Tier.** Floor · **Refs.** WCAG 1.4.4; SG-MOT-04.

#### SG-INT-07 · Sticky chrome budget (consent included)
**Requirement.** Combined height of all fixed/sticky elements ≤15% of viewport height at every breakpoint, and ≤64 px total under 700 px viewport height [judgment]. Never a sticky header plus sticky footer on content pages (no sticky sandwich). Sticky elements are opaque and never animate in/out on scroll direction changes. **Consent UI draws from this budget, not around it**: during the consent decision the combined cap is 25% of viewport; after the decision the standing budget applies; never top-sticky chrome plus bottom consent simultaneously; the consent banner never intersects the focused element's rect.
**Why.** Sticky chrome is content that moves relative to everything the user reads — permanent peripheral motion during every scroll — and it shrinks the stable reading viewport. Without the consent clause, a "passing" header plus a "passing" banner could cover 40% of a phone screen on first visit.
**Verify.** At 360×640, 768×1024, 1440×900: sum visible fixed/sticky heights; assert budgets in both consent and post-consent states; assert zero scroll-driven class/transform mutations on chrome.
**Tier.** Target · **Refs.** WCAG 2.4.11; EDPB consent guidance (via SG-ATT-07).

#### SG-INT-08 · Modality discipline: dialogs open only on request
**Requirement.** Zero self-opening dialogs in any session state — no newsletter, exit-intent, discount, or app-install modals, ever. Legally mandated UI (consent, age gates) renders as a **non-modal banner** (≤25 vh, scroll never locked, main content readable), exiting the modal category structurally. Legitimate dialogs: focus moves in, background inert, Escape closes, close button ≥44 px in a fixed corner, focus returns to the invoker; maximum one modal layer.
**Why.** An unsolicited modal is an interruption attack: it seizes focus, occludes context, and demands an unscheduled executive-function task. Interruption research shows task-resumption penalties for everyone; for ADHD and autistic users the resumption cost is often the whole task. There is no "first one is free" discount (the round-1 one-interruption allowance is deleted).
**Verify.** Load each route, scroll three viewports, idle 60 s, move pointer toward viewport top: assert zero dialogs become visible without a trusted activation per the provenance rule (SG-INT-11); assert the dialog contract on each legitimate dialog.
**Tier.** Floor · **Refs.** WCAG 2.2.4 (AAA promoted); Mark, Gudith & Klocke 2008.

#### SG-INT-09 · Forms carry the executive-function load
**Requirement.** Every input has a permanently visible label (placeholder-as-label banned); autocomplete tokens per SC 1.3.5; no re-requesting in-session data (3.3.7); no memory-test authentication — paste allowed, password managers unblocked (3.3.8); errors inline with input preserved; multi-step flows show position and allow lossless backward navigation; submit buttons never disabled as the sole error signal.
**Why.** Forms are executive-function gauntlets. Visible labels and preserved input remove the memory component; checkout research shows these failures abandon neurotypical users too — neurodivergent users are simply abandoned first.
**Verify.** Per form: visible associated labels, zero placeholder-only fields, autocomplete tokens on identity fields; submit invalid data, assert values persist, errors linked, submit never the only signal.
**Tier.** Floor · **Refs.** WCAG 1.3.5, 3.3.2, 3.3.7, 3.3.8; COGA Objective 6; Baymard.

#### SG-INT-10 · Back-button and history integrity; find-in-page
**Requirement.** Every state the user would call "a place" has a URL; exactly one history entry per user navigation (no pushState stuffing or redirect traps); scroll position restores on back; transient layers close on Back on touch platforms without dead presses. Browser find must work on primary content: no virtualization or lazy-render strategy hides currently relevant text from Ctrl/Cmd+F without an equivalent in-page search.
**Why.** Back is the universal escape hatch — the one control users trust when an interface overwhelms them. Breaking it removes the exit from the overload situation. Find-in-page is the same trust contract for text.
**Verify.** Journey A→B→scroll→C, Back, Back: URLs retrace exactly, scrollY within 24 px; modal + Back closes without a dead press; query a below-the-fold string via find and assert a hit.
**Tier.** Target · **Refs.** NN/g back-button research; `history.scrollRestoration`.

#### SG-INT-11 · No focus or context theft; the provenance rule
**Requirement.** Focus moves only on user-initiated navigation or dialog open — never stolen by late-loading widgets, chat bubbles, ads, or validation. **Canonical provenance rule (used by every interruption, focus, dialog, and media check):** a state change is user-attributed iff it occurs within 500 ms of a trusted user event and `navigator.userActivation.isActive` was true at the initiating call; framework-scheduler deferrals beyond 500 ms require a manifest exception. No auto-submitting selects, no auto-advancing fields, no unannounced new windows; `autofocus` only on single-purpose pages.
**Why.** Focus theft is the keyboard equivalent of grabbing someone's hand mid-sentence. It destroys typing, disorients screen-reader users completely, and teaches the user the page can move them without consent at any moment. One shared definition replaces the three conflicting windows of round 1.
**Verify.** Record `activeElement` changes for 60 s idle plus passive scroll: zero unattributed moves; instrument `focus()` call stacks against the provenance rule.
**Tier.** Target · **Refs.** WCAG 3.2.1, 3.2.2, 3.2.5; `navigator.userActivation`.

#### SG-INT-12 · SPA route-change focus and announcement contract
**Requirement.** On client-side navigation: `document.title` updates; focus moves to the main heading or main landmark (never remains on a removed node, never silently resets to body); the change is perceivable to assistive technology; scroll resets on forward navigation and restores on back.
**Why.** Where focus lands after soft navigation is the single most common SPA disorientation failure, and no WCAG criterion names it.
**Verify.** Scripted route change: assert `activeElement` is the h1/main, title changed, no focus on `<body>`.
**Tier.** Target · **Refs.** ARIA APG; extends SC 2.4.3 to soft navigation.

#### SG-INT-13 · Predictable component contracts
**Requirement.** Identical-looking components behave identically everywhere (SC 3.2.4); links navigate and buttons act — no div-with-onClick pseudo-controls; disclosure state persists where users expect it; **zero layout shift moves an interactive target after first input opportunity** (interactive-element CLS contribution = 0, at all tiers).
**Why.** Users build a behavioral model once and reuse it; violating it forces per-instance vigilance. Late shifts that move buttons cause misclicks that enrage everyone and defeat users with slower motor re-planning entirely.
**Verify.** Static lint plus axe-core for non-semantic interactive elements; layout-shift observer asserts no post-interactive shift entry affecting interactive nodes.
**Tier.** Target · **Refs.** WCAG 3.2.4; Core Web Vitals CLS rationale.

#### SG-INT-14 · The unified sensory-preference surface
**Requirement.** One "Sensory settings" panel — not four scattered switches — aggregating: motion (Full/Reduced/None), theme (light/dark/system), sound, haptics, and mechanical preferences (load-more vs infinite, no sticky header). Reachable in ≤2 interactions from any page; applies without reload via the same choke points as the media queries; defaults from the OS signals; machine-enumerable (a preferences registry agents can toggle and verify). **Asymmetric persistence (Floor):** refusals and calm preferences persist indefinitely and are never re-prompted; consent to sound/motion is an explicit three-state choice at the moment of enabling — "Always allow," "This session only" (default), "Never." Plus extensions: Irlen-style warm-tint overlay, reduced-contrast variant, per-category granularity.
**Why.** OS signals are coarse and unevenly supported (fewer than 2% of users set reduced motion; Android WebView coverage is inconsistent) — the in-page control is the only reliable delivery vehicle for the population this spec centers, so it cannot be a stretch goal. An unwanted sound is harm; a missing sound is a click — but silently discarding an explicit "always allow" is itself a broken promise, hence the three-state choice. Four settings surfaces would themselves fail the choice budget.
**Verify.** Locate the panel from any page in ≤2 interactions; cycle every state; reload and new-session asserts persistence semantics; None state yields `document.getAnimations().length === 0` site-wide.
**Tier.** Target (panel; refusal persistence Floor) / Plus (tint, granularity) · **Refs.** COGA (user control of presentation); CSS Media Queries L5; consolidates round-1 calm mode, theme control, and quiet mode.

---

### 4.5 Sound & media (SG-MED)

The governing rule: no sound, no motion, no vibration until the user asks; every ask reversible; every audio asset engineered to broadcast loudness discipline rather than left to chance.

#### SG-MED-01 · Zero autoplay audio, ever — and no transients on consent
**Requirement.** No page, view, or state transition emits audible sound without an explicit same-session user gesture on a control labeled as producing sound. Covers WebAudio, `<audio>`, unmuted `<video>`, ads, embeds, and third-party iframes; no exception for brand sounds or onboarding; browser autoplay policy is defense-in-depth, not the requirement. Even consented playback ramps: 100–200 ms fade-in on play/resume/seek, ≥50 ms fade-out on pause — startle response is rise-time dependent, and consent to audio is not consent to a transient. This check is unwaivable.
**Why.** Sound is the only channel a page can seize without the user's eyes on it; it cannot be looked away from. Unexpected sound is the most-reported sensory trigger for autistic users and people with misophonia or hyperacusis, and a startle event for everyone.
**Verify.** Load every route with browser autoplay policy disabled; 30 s with scroll/hover only: assert no media element is unpaused-unmuted-audible and all AudioContexts remain suspended; analyze the first 200 ms of consented output for ramp slope.
**Tier.** Floor (unwaivable) · **Refs.** WCAG 1.4.2 (A, exceeded — the 3 s allowance is rejected); misophonia/hyperacusis literature (Jastreboff).

#### SG-MED-02 · Reduced motion gates all moving media
**Requirement.** Under `prefers-reduced-motion: reduce`: background/hero video does not start, animated GIF/WebP/APNG render as static first frames, Lottie/canvas loops do not run, hover-to-preview is disabled. The play affordance remains — reduce means opt-in, not removal of content. Media a user explicitly starts plays normally (the "active user-initiated media region" exemption, SG-MOT-07) — but flash analysis still applies inside it; there is no user-request exception for seizure risk.
**Why.** Reduced motion is the user's explicit distress declaration; honoring it for CSS while video still autoplays treats a medical signal as a styling hint — the most common real-world failure.
**Verify.** Emulate reduced motion; assert every `<video>` paused, no multi-frame image animating, canvas regions frame-static outside user-initiated players; PEAT-class analysis still runs on playing media.
**Tier.** Floor · **Refs.** WCAG 2.3.3; CSS Media Queries L5; Val Head 2015.

#### SG-MED-03 · Background and hero video demoted
**Requirement.** Decorative full-bleed background video is replaced by a static image at Target and banned at Plus. During any migration waiver (per SG-MOT-02): respects reduced motion absolutely, autopauses >50% out of viewport or tab hidden, ≤15 s per loop with ≤1 auto-loop, passes flash analysis, and its pause choice persists across the session.
**Why.** Background video is the highest sensory cost per unit of information on the web: largest retinal area, moving texture behind text, communicating nothing a still frame cannot.
**Verify.** Lint `<video autoplay muted loop>` without an associated persistent pause; set pause, reload, assert persistence; flash-scan the asset at ingest.
**Tier.** Target (static replacement) / Plus (ban) · **Refs.** WCAG 2.2.2 (exceeded); SG-MOT-02.

#### SG-MED-04 · Captions: present, closed, quality-budgeted, calmly rendered
**Requirement.** Floor: all prerecorded video with speech ships accurate closed captions as text tracks (WebVTT), never burned-in-only — users must be able to restyle. Live media gets live captions (1.2.4). Auto-generated captions are a draft until human-reviewed. Target — quality budget: verbatim or near-verbatim, speaker ID, bracketed non-speech events, ≤2 lines/cue, ≤37 chars/line, reading rate ≤160–180 wpm, sync ±0.3 s. Target — default rendering: caption text at L* 85–93 (not #FFF) on a solid or ≥85%-opacity dark scrim band at L* 8–18 (not #000), font-size ≥ max(16 px, ~4% of video height) — the visual band applies to the one text most likely to sit over moving luminance noise. Caption text is exempt from reading-level scoring; the rate budget is its readability metric.
**Why.** Captions serve deaf/HoH users first, and the universal case is overwhelming: the majority of social video is watched muted. Default WebVTT rendering (pure white on translucent black over motion) composites the two things the visual chapter bans.
**Verify.** For each video with detected speech, assert a captions track; parse VTT against the budgets; audit `::cue`/player styles against the rendering numbers.
**Tier.** Floor (presence) / Target (quality, rendering) · **Refs.** WCAG 1.2.2, 1.2.4; BBC Subtitle Guidelines.

#### SG-MED-05 · Audio description
**Requirement.** Prerecorded video with visual-only information ships an audio description track or media alternative (SC 1.2.5 — Level AA; its absence from round 1 was itself a finding). Extended audio description (1.2.7) at Plus. AD mixes pass the loudness budget: description voice within 2 LU of program dialogue, bed ducked per 1.4.7.
**Why.** The Gate cannot claim beyond-compliance while omitting an AA criterion. AD also serves eyes-busy and screen-off listening for everyone.
**Verify.** Media inventory: every qualifying video maps to an AD track or alternative; loudness-scan AD renditions.
**Tier.** Floor (1.2.5) / Plus (1.2.7) · **Refs.** WCAG 1.2.5, 1.2.7, 1.4.7.

#### SG-MED-06 · Transcripts for everything with a timeline
**Requirement.** Floor: audio-only content ships a full text transcript (1.2.1); video ships a descriptive transcript (1.2.3) — semantic HTML on-page or one labeled click away, indexable, selectable, copyable; never a PDF, never behind a form. Target: descriptive transcript meets 1.2.8 and is time-synced (clicking a paragraph seeks the player). Transcript text is exempt from reading-level scoring; quality review is a human G2 item; ASR-based coverage checks pin the model version in the gate report.
**Why.** Transcripts are the escape hatch from the timeline itself: reading at 3–5× listening speed, searching, re-reading. The clearest good-for-everybody artifact in media — and the SEO/retrieval surface that sells it to stakeholders.
**Verify.** For each media URL, fuzzy-match pinned-model ASR output against on-page text or a link named "transcript" (presence/coverage at Floor); content-type text/html.
**Tier.** Floor / Target ladder · **Refs.** WCAG 1.2.1, 1.2.3, 1.2.8.

#### SG-MED-07 · Loudness normalization (EBU R128 discipline)
**Requirement.** First-party audio/video normalized: integrated loudness −16 LUFS ±1 LU (−14 acceptable to match a host platform), true peak ≤ −1 dBTP, per ITU-R BS.1770-4. No segment (ads, stingers, mid-rolls) exceeds program loudness by >2 LU; episodic catalogs vary ≤2 LU across episodes. UI/notification sounds sit at or below −20 LUFS-equivalent short-term [judgment — no published standard exists for earcons].
**Why.** Loudness jumps are the startle pattern broadcast regulators had to legislate against (CALM Act) because neurotypical viewers complained en masse — the universal tax, documented in law. For hyperacusic listeners a 6 LU jump is physically painful.
**Verify.** `ffmpeg ebur128` over every shipped asset; fail out-of-budget integrated loudness, true peak, segment delta, or catalog spread. Fully deterministic, off-the-shelf.
**Tier.** Target · **Refs.** ITU-R BS.1770-4; EBU R128; AES TD1004; ATSC A/85 / US CALM Act.

#### SG-MED-08 · Speech-to-background separation
**Requirement.** Where speech carries the information, background audio sits ≥20 dB below speech, or is absent, or is independently mutable — SC 1.4.7 (AAA) adopted for first-party produced media. No music bed under spoken tutorials/demos at Plus. Stems are required at SG-Target for first-party productions (a production-contract requirement), making the delta an exact measurement; without stems, source-separation estimates are advisory-only with the model version pinned — never merge-blocking.
**Why.** Speech-in-noise separation is disproportionately hard with auditory processing differences (elevated rates in autism; O'Connor 2012) and degrades comprehension for everyone — broadcast audiences complain about music beds in numbers.
**Verify.** With stems: LUFS delta between speech and bed during speech regions ≥20 LU. Without: flag <15 dB for human review.
**Tier.** Target · **Refs.** WCAG 1.4.7 (AAA); O'Connor 2012; BBC audience research.

#### SG-MED-09 · Notification and UI sounds: silent by default
**Requirement.** All notification/success/error/interaction sounds ship OFF and enable per-category. Enabled sounds: ≤400 ms, no looping or escalation, ≥5 s between same-category sounds (bursts coalesce), never the sole channel (simultaneous visual equivalent required). Sounds duck rather than stack over user-started media. No earcon fires in the same macrotask as an `aria-live` injection carrying the same information (stacked speech plus chime is an auditory-processing worst case). Safety-critical alarms (regulated medical/industrial/emergency only) live in a closed, governance-owned exception enum with named approver, visual equivalent, and loudness ceiling — "important product notification" does not qualify.
**Why.** Notification chimes are designed startle responses; default-off makes the honest choice the default. The closed enum keeps the safety exception from being claimed by marketing.
**Verify.** Fresh profile: drive all notification flows, assert zero audio; with sounds enabled, 10 events in 5 s yields ≤2 emissions, none >400 ms; audit every non-user-initiated play() call site for the preference guard.
**Tier.** Floor · **Refs.** WCAG 1.4.2; COGA (avoid distraction).

#### SG-MED-10 · Haptics are opt-in and bounded
**Requirement.** `navigator.vibrate` (and native haptic bridges) fires only after explicit opt-in, never on load/scroll/passive events; pulses ≤200 ms, total pattern ≤500 ms, no repeats; OS haptics-off respected. Repeated-buzz "recall" patterns are banned.
**Why.** Vibration is touch — the most intimate channel a device has — and unsolicited touch is an acute stressor for many autistic people. There is no haptic mute button.
**Verify.** Stub `navigator.vibrate` in integration tests: zero calls before the labeled opt-in; static-scan literal patterns for total >500 ms.
**Tier.** Floor · **Refs.** WCAG 2.5.4 (analogous consent logic); platform HIG values as provisional thresholds [judgment].

#### SG-MED-11 · Media player control contract
**Requirement.** First-party players expose: persistent (not hover-only) controls with visible focus; full keyboard operation with single-key shortcuts active **only while the player has focus** (SC 2.1.4's focus exception) and remappable; independent volume (1.4.2); playback rate 0.5–2× in ≤0.25 steps with pitch correction; 10–15 s skip buttons; Media Session metadata; arrow-key scrubbing (no drag precision required). "Autoplay next" is OFF by default; after opt-in to continuous play the next item is announced by a **static** notice ("Next: [title] — Cancel") — no ticking digits, no shrinking ring, no per-second DOM mutation.
**Why.** Rate control and skip-back are primary comprehension tools for auditory-processing and attention differences — and the same features every commuter uses. A countdown-to-next overlay is the urgency device the spec bans elsewhere; opt-in does not launder the mechanism.
**Verify.** Keyboard-only traversal operates every control; focus body, press "k," assert nothing; finish a video on defaults and assert no second video starts within 60 s; assert no sub-60 s text mutation in any next-up component.
**Tier.** Target · **Refs.** WCAG 1.4.2, 2.1.4; W3C Media Session API.

#### SG-MED-12 · User-generated-content media discipline
**Requirement.** Voice notes and chat audio never auto-play or auto-advance; user-posted GIFs/videos/stickers in feeds render as static first frames until activated (the facade rule extended to first-party feeds); incoming-message sounds draw from the notification budget (off by default, coalesced).
**Why.** UGC is the loophole through which autoplaying motion re-enters "compliant" products; the feed is first-party surface and owns its sensory behavior.
**Verify.** Seed a test feed with animated media; assert first-frame-static rendering pre-activation and zero audio on message receipt in a fresh profile.
**Tier.** Target · **Refs.** SG-MOT-02; SG-MED-09.

#### SG-MED-13 · Long-form audio: chapters, mono safety, honest mid-rolls
**Requirement.** Episodic audio ships chapter markers at topic boundaries ≤10 min apart, a time-synced transcript, per-episode loudness consistency (SG-MED-07), mid-rolls within 2 LU of program, and mono compatibility (speech band survives L+R summing without >6 dB loss) for single-ear listening.
**Why.** Long-form audio is a working-memory marathon; chapters give re-entry points after attention lapses; mono safety serves single-earbud listeners and unilateral hearing loss; loud mid-rolls are podcasting's unlegislated CALM Act violation.
**Verify.** Feed CI: chapters present with gaps ≤10 min on episodes >20 min; ebur128 on ad-inserted renditions; null-test mono sum in the 300 Hz–3 kHz band; `<podcast:transcript>` resolvable.
**Tier.** Plus · **Refs.** EBU R128; podcast namespace.

---

### 4.6 Attention & interruption (SG-ATT)

The governing rule: attention is a budgeted resource the page must account for. A site gets zero self-initiated interruptions by default and earns each exception through user action or legal mandate. **Session definition (normative for all budgets):** one origin, continuous engagement with gaps <30 minutes; budgets reset at session start; SPA route changes are the same session.

#### SG-ATT-01 · Zero self-initiated interruptions
**Requirement.** Zero self-opening modals, interstitials, slide-ins, or chat pop-opens in any session state (aligned with SG-INT-08; the round-1 "max 1 after 30 s" allowance is deleted — interruption research shows no first-one-free discount). At most one overlay may exist concurrently, ever. Legal mandates render as non-modal banners per SG-INT-08.
**Why.** Each interruption forces re-orientation; resumption is slow and error-prone for all users (Mark et al. 2008) and can end the session for autistic and ADHD users who cannot cheaply rebuild task context. A numeric budget converts "be respectful" into an auditable quantity — and the number is zero.
**Verify.** Overlay census across a scripted session: every dialog/high-z overlay appearance satisfies the provenance rule (SG-INT-11); concurrent overlays ≤1; zero in a no-interaction run.
**Tier.** Floor · **Refs.** WCAG 2.2.4 (AAA promoted); Mark, Gudith & Klocke 2008; Bailey & Konstan 2006.

#### SG-ATT-02 · The toast contract
**Requirement.** One normative table for every transient message. (a) Purely informational toasts confirming the user's immediately preceding action, redundant with visible persistent state: may auto-dismiss after ≥5 s **only if** also recorded in a user-summoned message log. (b) Actionable toasts (containing a control): persist ≥20 s minimum; Target: until dismissed. (c) Errors and anything required to proceed: never auto-dismiss and never toast-only. Max 1 toast visible; overflow coalesces ("3 files saved"); every toast has a dismiss control; `aria-live="polite"` except task-blocking errors. Undo regions are exempt from the concurrency cap but coalesce per SG-COG-08.
**Why.** Toast storms are serial interruptions; auto-dismissing errors punish slower readers; but a "Saved" pinned forever is its own attention residue. The rule is "the user's memory is never the system of record" — not "nothing ever disappears." (Replaces four incompatible round-1 rules.)
**Verify.** Continuous census: visible toast count ≤1; alert-role toasts persist until dismissed; status-role timers ≥5 s with a corresponding log entry; no `aria-live="assertive"` outside error paths.
**Tier.** Target · **Refs.** WCAG 2.2.1, 2.2.4.

#### SG-ATT-03 · Live-update containment
**Requirement.** No content visibly self-updates outside regions the user opted into. Ambient live counters, stock-style tickers, "X viewing now" pulses: banned as decoration. Where live data is the product: user-enabled this session, batched ≥5 s, in-place with zero layout shift, visible pause control. These admission criteria are the sensory manifest's test for any live-region exemption (SG-GOV-06).
**Why.** Peripheral change detection is pre-attentive and unignorable; a moving number in the corner degrades reading comprehension for everyone and can make a page unusable for users with attention-regulation differences.
**Verify.** MutationObserver over body for 30 s idle: zero visible mutations outside registered user-enabled regions; permitted regions update ≥5 s apart with CLS delta 0.
**Tier.** Target · **Refs.** WCAG 2.2.2; COGA (prevent distraction).

#### SG-ATT-04 · Permission prompts only on invitation
**Requirement.** Notification, geolocation, and camera/mic requests fire only from a user gesture on a contextual, labeled affordance that explains the value first (double opt-in). Never on load, scroll, or exit. Declines remembered (re-prompt only if platform storage is genuinely evicted, minimum 90-day interval).
**Why.** The browser permission dialog is the highest-interrupt UI a page can trigger — modal, system-level, anxiety-inducing. Browsers already quarantine abusers; the Gate makes their heuristic a hard rule.
**Verify.** Wrap the permission APIs: every call has `navigator.userActivation.isActive === true` and an activating element naming the capability; zero calls in a 60 s no-interaction run.
**Tier.** Floor · **Refs.** Chrome/Firefox quieter-permission UI; SG-INT-11 provenance rule.

#### SG-ATT-05 · Badge and red-dot budget
**Requirement.** Attention markers (dots, count badges, "NEW" tags) appear only for user-caused, user-actionable state — never for marketing or re-engagement. Max 2 markers per viewport; every badge is cleared by the action it points to; no pulse/shake/glow animation on any marker or CTA.
**Why.** Red dots exploit variable-ratio reinforcement — the slot-machine schedule — and unclearable badges are a documented anxiety trigger, acutely for completion-sensitive profiles. Capping and grounding them keeps the signal honest for everyone.
**Verify.** Badge census ≤2 per viewport; each traceable to user-scoped actionable data; removed after its target action; `animation-iteration-count` finite on all markers.
**Tier.** Target · **Refs.** COGA; FTC dark-patterns framing.

#### SG-ATT-06 · Urgency honesty
**Requirement.** Countdown timers only for real, server-persisted deadlines that survive reload and incognito; fabricated scarcity and resetting timers banned; real deadlines render as static text at ≥60 s granularity — no ticking seconds. Enforcement split: the client half is CI-checkable (no sub-60 s DOM mutation in deadline components; identical timestamps across two fresh sessions; no `Math.random` feeding scarcity strings); the truth half is a **signed attestation** by a named business owner in the conformance manifest — false attestation is grounds for claim revocation. Assertions cannot verify a lying backend; accountability can.
**Why.** Manufactured urgency manipulates the threat response and is disproportionately coercive for users with anxiety disorders; fake urgency is among the most prevalent dark patterns measured at scale (Mathur et al. 2019) and is FTC-actionable.
**Verify.** As stated: split client checks in CI; attestation recorded in the gate report.
**Tier.** Floor · **Refs.** Mathur et al. 2019; FTC 2022; SC 2.2.3.

#### SG-ATT-07 · Consent UI parity
**Requirement.** First layer of any consent banner offers "Reject all" with identical prominence to "Accept all" (same element type, size, contrast class — per EDPB guidance); banner ≤25% of viewport height, never full-screen, never blocks scroll or reading; rejection is one click and persists (≥6-month minimum re-prompt interval; refusals never expire per the asymmetric-persistence principle). Counts against the fixed-chrome budget per SG-INT-07.
**Why.** The consent banner is often a site's first act, and dark-pattern consent is a deliberate cognitive-load attack that hits executive-function differences hardest. Everyone else rage-clicks Accept — which is the point, and the ban.
**Verify.** Assert first-layer reject; diff computed styles of accept vs reject within 10%; banner height ≤25 vh, scroll unlocked; post-rejection reload asserts no re-prompt.
**Tier.** Floor · **Refs.** EDPB Guidelines 03/2022; GDPR/ePrivacy; EU DSA Art. 25.

#### SG-ATT-08 · Pagination over infinite scroll; endpoints exist
**Requirement.** Infinite scroll is banned wherever the user has a completable goal (search results, product lists, docs, inboxes): use pagination or explicit "Load more"; footer reachable; position and URL state restore on back. Genuinely open-ended feeds must offer a paged mode and render a natural stopping cue ("You're all caught up") after a default or user-configured item count, with further fetch requiring explicit action.
**Why.** Endpoints are how humans regulate disengagement; infinite scroll is a variable-reward loop that specifically exploits weaker inhibitory control (ADHD, autistic hyperfocus) while costing every user their sense of place and their footer.
**Verify.** Scroll to document end with zero clicks: no tail-triggered fetch; footer visible; back-navigation restores position; feed mode renders the endpoint cue at N items.
**Tier.** Target · **Refs.** NN/g; COGA.

#### SG-ATT-09 · Third-party embeds and ads behind facades; ad density budget
**Requirement.** All third-party embeds (video, social, maps, chat) load as static facades activated by click — zero third-party bytes before the gesture. Zero animated ad creative; all programmatic slots reserved-size (0 CLS contribution); no third-party script may create overlays or play audio. Ads: Better Ads Standards as the floor, exceeded at Target — ≤1 ad per viewport, static creative only, no expanding formats.
**Why.** Embeds are interruptions the page author outsourced but the user still pays for. Facades return control — and win on performance for every visitor. Unverifiable content is failing content (SG-GOV-07).
**Verify.** Network log at idle: zero requests to embed/ad origins pre-click; no media/AudioContext playback without gesture; per-viewport ad census; CLS attribution.
**Tier.** Target · **Refs.** WCAG 1.4.2; Coalition for Better Ads; Google interstitial penalty (2017).

#### SG-ATT-10 · Change on request only
**Requirement.** No auto-refresh or meta-refresh, no auto-advancing wizard steps, no redirect-on-timer, no focus stealing (SC 3.2.5 held normative; provenance per SG-INT-11). Timeouts warn per 2.2.1 and preserve data per SG-COG-04.
**Why.** Auto-refresh discards the user's working state — the digital equivalent of snatching a paper off someone's desk. Screen-reader, magnification, and slow-reading users lose the most; everyone mid-sentence loses something.
**Verify.** Grep for `http-equiv=refresh` and timer-driven location changes; record `activeElement` provenance; timeout simulation asserts warning and state restoration.
**Tier.** Floor · **Refs.** WCAG 3.2.5 (AAA promoted), 2.2.1.

#### SG-ATT-11 · Single-emphasis viewport
**Requirement.** At most 1 primary call-to-action per viewport; ≤2 total emphasized elements per viewport, measured by the unified colorimetric detector shared with SG-VIS-05 (emphasized iff OKLCH C >0.15 or local Lc >60 over >1% of viewport). Promotional inline banners: max 1 per page, dismissible, dismissal persisted.
**Why.** Salience is zero-sum: every added "look here" devalues the others and raises scan cost. One thing can be most important per screen; users with attention differences are otherwise forced into exhaustive serial scanning. (Promoted from Plus: it is one of the cheapest checks in the spec and directly operationalizes COGA Objective 3.)
**Verify.** Per mobile and desktop viewport: census against the shared detector; ≤1 primary, ≤2 emphasized; promo banner ≤1 with persisted dismissal.
**Tier.** Target · **Refs.** COGA Objective 3; SG-VIS-05.

#### SG-ATT-12 · Chat-widget discipline
**Requirement.** Chat launchers are static, silent, and badge-free until user-opened; proactive messages ("Hi! Need help?") are banned; the widget loads behind a facade (zero vendor bytes pre-click).
**Why.** The auto-opening chat bubble fires a message preview, a sound, and a badge simultaneously — three attention grabs in one component, uninvited.
**Verify.** 60 s idle plus three-viewport scroll: no chat DOM growth, no audio, no badge mutation; network log clean of chat-vendor origins pre-click.
**Tier.** Target · **Refs.** SG-ATT-01; SG-GOV-07.

#### SG-ATT-13 · Title-bar and favicon capture ban
**Requirement.** `document.title` never alternates or increments on a timer; the favicon never swaps for attention; background-tab recall via title/favicon manipulation is banned.
**Why.** Off-canvas attention capture that no WCAG criterion addresses — blinking relocated to the tab strip, where it nags every glance at the browser chrome.
**Verify.** Monitor title and `link[rel=icon]` mutations for 60 s with the tab blurred: zero timer-driven changes.
**Tier.** Floor · **Refs.** Pure exceedance; no existing SC.

#### SG-ATT-14 · Manipulation mechanics
**Requirement.** No confirmshaming decline copy ("No thanks, I hate saving money"). No loss-aversion mechanics that threaten accrued state for absence: streaks pause rather than reset by default; no expiring points pressure in core flows. App promotion only as an inline, dismissible, dismissal-persistent banner ≤10 vh — full/partial-screen install interstitials banned. Notification wording is front-loaded and literal — actor, action, object in the first 60 characters; clickbait withholding ("Someone mentioned you…") banned. Sites sending web push declare a frequency cap and per-category one-click unsubscribe (policy attestation in the conformance map).
**Why.** These are time-pressure and threat-response levers that are not countdown timers and slipped every net: emotional coercion at decision points, anxiety mechanics dressed as engagement, and the mobile door-slam.
**Verify.** Copy lint for confirmshaming and withholding patterns; interstitial probe on mobile emulation; streak-mechanic review at G2; attestations recorded.
**Tier.** Target · **Refs.** FTC 2022; Google interstitial penalty; Mathur et al. 2019.

---

### 4.7 Standards mapping & the beyond-compliance delta (SG-STD)

The governing rule: "better than best practice" must be falsifiable. Every exceedance gets a named row; every number has exactly one home.

#### SG-STD-01 · Normative baseline: WCAG 2.2 AA plus a promoted AAA subset
**Requirement.** Full WCAG 2.2 A + AA conformance, with these AAA criteria promoted to normative: 2.3.2 Three Flashes; 2.3.3 Animation from Interactions; 2.2.3 No Timing (core flows); 2.2.4 Interruptions; 3.2.5 Change on Request; 1.4.6 Contrast (Enhanced) for body text.
**Why.** The spec cannot claim beyond-best-practice while failing the baseline, and the promoted subset is precisely the sensory/cognitive tier WCAG leaves optional — the population this spec centers.
**Verify.** axe-core (WCAG 2.2 A/AA ruleset) returns zero violations on all key routes — reported explicitly as a prerequisite, never as evidence of sensory conformance; manual SC audit of the promoted six recorded in the exceedance map.
**Tier.** Floor · **Refs.** WCAG 2.2; the anti-pattern "score laundering."

#### SG-STD-02 · Full user-preference media-query coverage
**Requirement.** Intentional, tested handling of six signals: `prefers-reduced-motion`, `prefers-contrast` (more and less), `forced-colors: active` (system color keywords pass through; no `forced-color-adjust: none` without a manifest entry), `prefers-color-scheme`, `prefers-reduced-data` (gates non-essential media/fonts), and `prefers-reduced-transparency`. Precedence is normative: visual ceilings apply to default rendering only; explicit user requests for more contrast void them (see SG-VIS-01).
**Why.** WCAG requires honoring none of these; supporting the complete set is a concrete, testable delta and a contract that OS-level sensory settings will actually be obeyed.
**Verify.** Emulate each signal; assert distinct screenshot-verified renders; controls visible under forced colors; byte weight drops under reduced-data; no translucency under reduced-transparency.
**Tier.** Target · **Refs.** CSS Media Queries L5; CSS Color Adjustment L1.

#### SG-STD-03 · Dual-metric contrast posture
**Requirement.** All text passes both WCAG 2.x ratios (1.4.3 AA; 1.4.6 AAA for body at Target) and APCA floors (body Lc ≥75; large text Lc ≥60), via Bridge-PCA for WCAG-2 compatibility until WCAG 3 stabilizes. Band and dark-theme caps are owned by SG-VIS-01/04; this parameter cross-references rather than restating numbers. The SC 1.4.8 user color-selection mechanism ships at Target (via SG-INT-14's preference surface) so the 1.4.6/1.4.8 exceedance claim is honest.
**Why.** WCAG 2.x ratio math mispredicts perceived contrast, especially in dark mode — the motivation for APCA in WCAG 3 drafts. No existing standard specifies any ceiling; the ceiling rows are pure exceedance, tagged [judgment].
**Verify.** CI runs apca-w3/Bridge-PCA across all design-token pairs; token lint per SG-VIS-04.
**Tier.** Target · **Refs.** APCA (WCAG 3 Working Draft); Bridge-PCA; WCAG 1.4.3/1.4.6/1.4.8.

#### SG-STD-04 · COGA guidance converted to countable budgets
**Requirement.** "Making Content Usable" Objective 3 operationalized as counts, all defined once elsewhere and cross-referenced here: ≤1 primary CTA per view (SG-ATT-11); ≤1 concurrent animation (SG-MOT-10); zero parallax (scroll-linked transform factor 0 or 1, SG-MOT-04); critical actions reachable without traversing promotional regions.
**Why.** COGA is an informative Note with no conformance tests — universally praised, rarely implemented. Countable budgets make citing it honest.
**Verify.** The referenced checks; plus a route walk asserting no promotional region sits between entry and each critical action.
**Tier.** Target · **Refs.** W3C COGA (2021), Objective 3.

#### SG-STD-05 · Layout stability ladder (owner of the number)
**Requirement.** CLS ≤0.05 at Floor (2× stricter than Core Web Vitals "good"); ≤0.02 at Target; and at **all** tiers zero layout-shift entries whose affected nodes include interactive elements after first input opportunity, and zero shift from late-injected consent, ads, or embeds. One measurement definition: 30 s no-input trace, per route, in the reference harness.
**Why.** Layout shift is motion, and a moved button causes misclicks at any CLS value. One ladder replaces the three conflicting round-1 budgets; a spec that disagrees with itself on a headline metric forfeits the falsifiability claim on page one.
**Verify.** Lighthouse CI budget assertion per route; layout-shift attribution for the interactive-element sub-rule.
**Tier.** Floor 0.05 / Target 0.02 · **Refs.** Core Web Vitals CLS; SC 3.2.5.

#### SG-STD-06 · Published SC-by-SC exceedance map
**Requirement.** A normative mapping table covering 100% of WCAG 2.2 A/AA criteria plus the promoted AAA subset, each row marked meets / exceeds / not-applicable with the specific delta stated; informative columns for EN 301 549 v3.2.1 clause 9, the DOJ ADA Title II rule, and the EAA. Ships in machine-readable form (ACT-Rules-style JSON) alongside prose. "Beyond compliance" language may appear only where a row documents a concrete exceedance. Every parameter in this spec cross-references ≥1 row.
**Why.** Without the map, "better than best practice" is marketing. With it, legal and procurement teams can reuse the Gate as evidence of conformance-plus — which is how the spec earns adoption inside organizations.
**Verify.** CI lint: a row per SC; no empty "exceeds" cell; every parameter cross-referenced.
**Tier.** Floor · **Refs.** WCAG 2.2; EN 301 549; Directive 2019/882; DOJ ADA Title II rule (2024).

#### SG-STD-07 · Canonical constants and check-ID registry
**Requirement.** Every threshold in this spec (durations, CLS tiers, LUFS, Lc bands, budgets, counts, provenance windows) is defined exactly once in a versioned machine-readable file (`sensory-gate-tokens.json`); all chapters and harnesses import by reference; CI fails any check whose literal threshold bypasses the registry. Every check carries a stable namespaced ID (the SG-XXX-NN scheme) referenced by waivers, reports, baselines, and the exceedance map.
**Why.** Round 1 shipped three values for the reduced-motion fade cap and two for CLS. Three constants means zero constants; the registry is the structural fix. Stable IDs are what let the waiver ledger and version diffing work at all.
**Verify.** Registry lint; literal-threshold grep over check implementations.
**Tier.** Floor · **Refs.** Internal governance; ACT Rules format.

#### SG-STD-08 · Conformance scope declaration
**Requirement.** Every gate report and public claim embeds a machine-readable scope manifest: scope enum (site / route-set / template / component), enumerated sampled routes (all template archetypes plus top-N by traffic), and the spec version claimed against.
**Why.** WCAG's conformance model is page-level; the Gate budgets per view and per component. Without a declared referent, "Sensory Gate Passed" means nothing and cannot map onto EN 301 549 or ADA evidentiary use.
**Verify.** Report schema validation; claim renderer refuses to render without a scope block.
**Tier.** Floor · **Refs.** WCAG conformance model; SG-GOV-10.

#### SG-STD-09 · Threshold provenance discipline
**Requirement.** Every numeric threshold carries [evidence] or [judgment]; the spec maintains a research changelog; [judgment] values (the Lc ceiling, whitespace fraction, sticky budget, idle windows, oscillation cap) are scheduled for validation in G3 user testing and may change only per the semver policy.
**Why.** This is what keeps "better than best practice" honest when a number turns out wrong — and several will.
**Verify.** Spec lint: no untagged threshold; changelog rows for every threshold change.
**Tier.** Floor (for this spec and adopter extensions) · **Refs.** Versioning policy above.

#### SG-STD-10 · Localization budget registry
**Requirement.** A per-locale equivalents table for language-dependent budgets: readability metric (e.g., LIX for Scandinavian languages, Wiener Sachtextformel for German, character-based measures for CJK), caption line/rate budgets per script, RTL start-alignment. Shipping a locale without a registered metric demotes the affected checks to report-only for that locale — never silently passing.
**Why.** Flesch-Kincaid is English-calibrated; 37-chars/line and 45–75 ch are Latin-script assumptions. Untested budgets must not print badges.
**Verify.** Locale manifest lint at build; per-locale check status in the gate report.
**Tier.** Target · **Refs.** SG-COG-01; BBC per-language subtitle guidance.

#### SG-STD-11 · Zoom-state re-verification
**Requirement.** All viewport-relative budgets — sticky chrome ≤15%, whitespace, salience counts, target sizes, consent ≤25 vh — are re-asserted at 200% and 400% zoom.
**Why.** No round-1 lens ran its budgets under magnification, where sticky chrome and modals routinely swallow the entire viewport for low-vision users. The checks already exist; they need two more viewport states.
**Verify.** Re-run the relevant assertions at the zoom states in the reference harness.
**Tier.** Target · **Refs.** WCAG 1.4.4, 1.4.10.

#### SG-STD-12 · Public sensory conformance statement
**Requirement.** Generate a user-facing, plain-language sensory statement from the exceedance map: what is off by default, what controls exist and where, spec version and report hash. The statement itself passes SG-COG-01.
**Why.** EN 301 549 and the EAA expect a published accessibility statement; this is the user-visible half of the machine-readable report — the thing an end user can read before trusting a site.
**Verify.** Statement generated from map data (not hand-maintained); readability check applies.
**Tier.** Target · **Refs.** EN 301 549; EAA; SG-STD-06.

---

### 4.8 Measurement, agentic checks & operating the gate (SG-GOV)

The governing rule: a specification without enforcement is a poster on a wall. The existing audit stack (axe-core, Lighthouse) inspects static DOM and is nearly blind to the sensory dimension — motion, flash, autoplay, and interruption are runtime phenomena requiring a purpose-built harness. Automation measures; an accountable human certifies.

#### SG-GOV-01 · Reduced-motion parity render test
**Requirement.** Under emulated `prefers-reduced-motion: reduce`, every route reaches load-idle with zero running animations beyond opacity/color fades ≤200 ms (constants registry), and no content or function is lost relative to the default render.
**Why.** Reduced motion is the one explicit distress signal a user can send; honoring it partially is a broken promise, and parity testing catches the "reduce = broken layout" failure mode so respecting the signal never punishes the sender.
**Verify.** Playwright: `emulateMedia({reducedMotion:'reduce'})`; assert `getAnimations()` census; DOM text/interactive census equals the default render's.
**Tier.** Floor · **Refs.** WCAG 2.3.3; SG-MOT-01.

#### SG-GOV-02 · Zero autonomous motion at load
**Requirement.** Even without any preference signal set, zero non-user-initiated motion at load — no entrance choreography, no "one loop" brand motion — except manifest-listed loading indicators that resolve. The 5 s and 30 s marks are **measurement windows for the check, never a permission**: assert `getAnimations()` empty of unallowlisted entries at load-idle, re-assert at +5 s and +30 s. (Round 1's 5-second grace is deleted: it read WCAG 2.2.2's allowance back into a spec whose thesis is that 2.2.2 is the floor we exceed.)
**Why.** Fewer than 2% of users ever find the OS toggle; a spec that is only safe behind an opt-in query ships strobe by default.
**Verify.** As stated, plus CDP timer instrumentation: no interval/timeout/rAF callback mutates transform, opacity, filter, or scroll position in the first 10 s absent a gesture (catches JS carousels invisible to CSS audits).
**Tier.** Floor · **Refs.** WCAG 2.2.2 (exceeded); SG-MOT-05/07.

#### SG-GOV-03 · Flash analysis: the algorithm, not the tool
**Requirement.** The spec specifies the algorithm — the WCAG general-flash and red-flash definitions applied to frame captures — with an open reference implementation in the spec repo; PEAT is the validation cross-check, not the CI dependency (it has no headless mode). Capture at ≥60 fps for on-page effects (30 fps aliases flicker above ~15 Hz — a known blind spot the one physical-harm check cannot afford); video assets analyzed at native frame rate at ingest. Cadence: asset-ingest analysis per-PR at Floor (deterministic, cheap, unwaivable); full-page frame-capture analysis nightly and at release gates at Target. The Nyquist limit of the capture rate is documented in the report.
**Why.** Flash prevention is unwaivable and must therefore be implementable; a merge-blocking check that cannot run in CI, or that aliases the frequencies it exists to catch, is worse than none.
**Verify.** As stated; zero general-flash or red-flash findings, any size.
**Tier.** Floor (asset ingest, unwaivable) / Target (full-page cadence) · **Refs.** WCAG 2.3.1/2.3.2; PEAT methodology; SG-MOT-03.

#### SG-GOV-04 · Autoplay and media-state audit
**Requirement.** DOM: `querySelectorAll('[autoplay], marquee, blink').length === 0`; every media element paused at load-idle; no multi-frame image bytes fetched pre-gesture beyond posters; instrumented `play()` never called pre-gesture. Audible autoplay is unwaivable; muted moving media follows the SG-MOT-02 waiver path.
**Why.** The enforcement half of the spec's clearest delta.
**Verify.** As stated, plus network trace: zero `video/*` bytes pre-gesture.
**Tier.** Floor · **Refs.** WCAG 1.4.2, 2.2.2 (both exceeded).

#### SG-GOV-05 · 100% reduced-motion guard coverage (static)
**Requirement.** Every animation/transition declaration in shipped CSS and every WAAPI/JS animation call site is statically provably guarded — inside `@media (prefers-reduced-motion: no-preference)`, paired with a reduce override, or registered in the sensory manifest. Coverage = 100%, computed and reported.
**Why.** Runtime tests sample routes; static analysis covers hover, error, and empty states the crawler never reaches. Guard-by-default makes the safe path the lazy path — the only pattern that survives team turnover.
**Verify.** PostCSS/stylelint pass over the built bundle: guarded/total = 1.0; ESLint flags unguarded `element.animate()`/rAF loops; ratio in the gate report.
**Tier.** Floor · **Refs.** SG-MOT-01.

#### SG-GOV-06 · The sensory manifest (unified exception schema)
**Requirement.** One version-controlled manifest is the single exception oracle for the whole spec, replacing round 1's four ad-hoc escape hatches. Schema: {surface/selector or call site, exceptionType ∈ closed enum [feedback, orientation/state-continuity, loading, live-data-product, essential-progress, legal-mandate, irreversible-action], duration/trigger where applicable, named human approver, expiry-or-review-date}. "Delight" is not a purpose. Pre-approved orientation templates (SG-MOT-14) ship with the spec so comprehension-aiding motion is cheap to adopt and decorative motion expensive. Anything detected but not in the manifest fails the build.
**Why.** Budgets without provenance rot; four separate escape hatches are four loopholes. The manifest converts "should this move?" into a recorded decision with an owner, and gives agents an unambiguous oracle: registered and approved, or not shipping.
**Verify.** CI diff: (static motion set ∪ runtime census ∪ live regions ∪ media exemptions) ⊆ manifest; schema validation; approver ≠ author; branch protection requires the sensory-reviewers group on manifest changes.
**Tier.** Target · **Refs.** SG-GOV-09; SG-MOT-14; SG-ATT-03.

#### SG-GOV-07 · Third-party facade rule
**Requirement.** Any third-party embed the Gate cannot statically and dynamically verify ships as a click-to-load facade: static poster, explicit activation, no third-party bytes or iframes pre-gesture. **Unverifiable content is treated as failing content.**
**Why.** The most common gate bypass is "that's the vendor's iframe." The user experiences one page; sensory harm is origin-agnostic. Facades also happen to be a top performance pattern — everyone gets a faster page.
**Verify.** Network trace at load-idle: zero requests to embed/ad/chat origins on the blocklist pre-gesture; pre-gesture iframes are same-origin or hold their own passing report.
**Tier.** Target · **Refs.** SG-ATT-09, SG-ATT-12.

#### SG-GOV-08 · Waiver discipline
**Requirement.** A failing check may be bypassed only by a structured waiver committed to the repo: check ID, narrowest scope, named human owner, rationale, hard expiry ≤90 days. Expired waivers fail the build identically to the violation. Waiver author ≠ approver; agent identities appear in neither field. Unwaivable set: flash (SG-MOT-03/GOV-03) and audible autoplay (SG-MED-01).
**Why.** Every gate in software history has been killed by the permanent "temporary" exception. Expiring, owned, schema-validated waivers keep the escape hatch honest — and declaring physical-harm checks unwaivable encodes that some harms are not a business trade-off.
**Verify.** `waivers.yaml` schema validation; build fails on expiry, on unwaivable targets, and on self-approval.
**Tier.** Floor · **Refs.** Internal governance.

#### SG-GOV-09 · Governed autonomy: no agent self-certification
**Requirement.** An AI agent may execute checks, generate fixes, and draft reports. It may not: approve a manifest addition, author or approve a waiver, mark a failure resolved without a passing re-run, or publish a conformance claim. On any failure or new sensory surface, the agent's terminal action is halt-and-escalate to the named human sensory reviewer. Bot identities are excluded from the reviewer group at the VCS-permission level; the report's `certifiedBy` must resolve to a human against the org directory.
**Why.** An agent that both builds the UI and certifies it has a developer-approving-their-own-PR conflict of interest — at machine speed and scale. The human-as-gate rule is what makes agent-built UI trustworthy at all.
**Verify.** Branch protection configuration audit; report schema validation of `certifiedBy`.
**Tier.** Floor · **Refs.** Conformance model 3.3.

#### SG-GOV-10 · Versioned gate report and the public conformance surface
**Requirement.** Each run emits a JSON report — specVersion, commit SHA, per-check ID/tier/result/evidence URI, waivers applied, certifying human — validating against the published schema; reports against a spec >2 minor versions old fail; claims cite spec version + date + report hash. Publish `/.well-known/sensory-gate.json`: {specVersion, tier, reportHash, certifiedBy, expiry, exceedance-map URI} — the artifact an agent verifies before navigating a user to a site, and the thing a certification mark revokes against. **Supply-chain composition:** component-level reports federate (SBOM-style), but page-level checks — idle stillness, interruption budget, concurrency, CLS, facades — never inherit: a page of 40 individually conformant components can still swarm. The consuming product always runs the full page-level battery.
**Why.** Unversioned specs produce unfalsifiable claims ("we're compliant" — with what, as of when?). Versioned, hash-anchored reports make conformance a fact you can diff, regression-test, and revoke.
**Verify.** Schema validation; badge renderer refuses without a resolvable report hash; well-known URI resolution check.
**Tier.** Target · **Refs.** SG-STD-08.

#### SG-GOV-11 · The sensory regression ratchet
**Requirement.** Per-route sensory metrics — animated-element count, autonomous animation-seconds, media count, embed count, emphasized-element count, whitespace fraction (dense templates), CLS — are committed as a baseline. A PR may reduce or hold these; any increase requires an approved manifest or waiver event in the same PR. The ratchet only tightens.
**Why.** Sensory load never arrives as one big decision; it accretes one "small" banner at a time. A ratchet converts a thousand invisible increments into a thousand visible decisions — the mechanism that has successfully driven down bundle size and type errors. Ratchets also tolerate uncalibrated absolutes; gates don't.
**Verify.** `sensory-baseline.json` diff in CI; dashboard trends per release.
**Tier.** Target · **Refs.** SG-VIS-12.

#### SG-GOV-12 · Reference harness and determinism
**Requirement.** Floor: all checks run in the canonical environment — viewports 360×640 / 768×1024 / 1440×900, pinned browser build via CDP, frozen clock, seeded randomness, HAR-replayed network, storage state declared, browser autoplay policy disabled for MED checks, all six preference emulations available. Same commit + same spec version → identical results (modulo timestamps). Plus: the battery runs twice per pipeline; divergent checks are auto-quarantined to report-only and either fixed or removed within one release. A flaky check may never remain merge-blocking.
**Why.** Two teams running "the same check" in different environments both print the badge and mean different things. A gate that fails randomly gets scripted around within a month, taking the legitimate failures with it.
**Verify.** Harness config hash in every report; quarantine issues auto-filed on divergence.
**Tier.** Floor (environment) / Plus (double-run automation) · **Refs.** SG-STD-07.

#### SG-GOV-13 · Production canary and content-author gate
**Requirement.** (a) A scheduled synthetic run of the floor battery (idle stillness, autoplay, overlay census, flash heuristic) against production, N times/day per template archetype, with alerting and a named responder SLA. (b) The same string/motion/media lints exposed at CMS publish time — content, marketing tags, A/B tools, and ad creative ship without ever passing CI, and the gate must meet them where they enter. (c) The conformance claim is suspended, not just noted, when the canary fails for >24 h.
**Why.** CI gates the diff; a badge that survives a marketing-tag strobe is a fraud. Point-in-time audits decay with the first deploy — the per-change and post-ship gates together make the sensory contract as durable as the type checker.
**Verify.** Canary run logs and suspension events in the public report history.
**Tier.** Target · **Refs.** Anti-pattern "audit theater."

#### SG-GOV-14 · SG-Plus external audit with neurodivergent user testing
**Requirement.** Annually and per major redesign: an independent audit of the gate pipeline itself (CI config hash matches published config; sample re-run reproduction), plus moderated sessions with **paid** neurodivergent participants — ≥5 participants across ≥3 sensitivity profiles (autistic, ADHD, vestibular, photosensitive representation) — with findings triaged into the spec's tracker and a public remediation log. Badge issuance is contingent on all artifacts.
**Why.** Self-certification measures what the instruments see; affected users find what instruments cannot (the technically compliant page that still feels like an airport). Auditing the pipeline closes the "checks were disabled in March" hole. Paying the experts with lived experience is both epistemically and ethically the point.
**Verify.** The four audit artifacts, published.
**Tier.** Plus · **Refs.** Conformance model 3.2.

---

## 5. Resolved tensions

The cross-advise round was adversarial by design. These are the most consequential conflicts and how this draft resolves them — evidence that the spec's reasoning has been tested, not just asserted.

**1. Maximum contrast vs halation.** The standards lens initially preferred "Lc ≥90, higher better"; the visual lens showed that visual-stress evidence establishes discomfort rising again at the top of the range. Resolution: a **contrast band** (Lc 75–100, design zone 80–95), not a floor with a preference for more — with the ceiling applying to default rendering only and **void wherever the user explicitly requests more contrast** (`prefers-contrast: more`, forced colors, user stylesheets). User request beats spec ceiling, always. The ceiling is honestly tagged [judgment].

**2. Three different autoplay floors.** Media-sound's round-1 floor conditionally permitted muted autoplay; motion, standards, and governance banned it at floor. All eight round-2 reviews converged: **zero autoplay of moving media is the single floor**; the five conditions survive only as a time-boxed migration waiver (≤90 days, named owner) — recorded debt, never a passing state. Audible autoplay is banned absolutely and unwaivably.

**3. Motion ban vs motion as comprehension aid.** The cognition lens argued that teleporting state changes carry their own re-orientation cost (Tversky et al.: animation helps only when it carries state-continuity information). Resolution: the **causality/state-continuity exemption** — motion may aid orientation only when user-triggered, ≤250 ms, compositor-safe, and registered in the sensory manifest under a closed purpose enum with pre-approved templates; motion is never the sole carrier of state; "delight" is not a purpose.

**4. Plain language vs expert content and transcript fidelity.** A blanket Flesch-Kincaid gate would flag every faithful transcript, every legal document, and this specification itself. Resolution: the reading-level floor is **scoped to task-path strings**; expert content conforms via the WCAG 3.1.5 summary mechanism; captions and transcripts are exempt (fidelity is their job; the caption rate budget is their readability metric); non-English locales need a registered metric or the check is report-only.

**5. Four incompatible toast rules.** Cognition, attention, interaction, and standards shipped four lifetimes for one component — and standards' total auto-dismiss ban would have made every "Saved" confirmation permanent clutter. Resolution: the unified **toast contract** (SG-ATT-02): errors never auto-dismiss and are never toast-only; actionable messages persist ≥20 s; informational confirmations of the user's own action may auto-dismiss at ≥5 s only if recallable from a message log. The principle: the user's memory is never the system of record — not "nothing ever disappears."

**6. Numeric drift.** Three CLS budgets, three reduced-motion fade caps, three "user-initiated" provenance windows across the eight positions. Resolution: the **canonical constants registry** (SG-STD-07) — CLS 0.05 Floor / 0.02 Target with the interactive-shift-zero sub-rule at all tiers; 200 ms reduced-motion fade cap; one provenance rule (500 ms + `navigator.userActivation`). A spec whose own numbers disagree imposes on implementers exactly the extraneous load it forbids in UIs.

**7. Whitespace and density vs expert tools.** The visual lens's 30% whitespace gate would fail good dashboards, where density in service of comparison is cognitive support — cross-screen comparison costs more working memory than proximity does. Resolution: the whitespace fraction hard-gates **prose templates only**; dense-app templates are governed by measurable spacing mechanics and the regression ratchet.

**8. Importance vs automatability.** Several vital checks (FFT pattern-glare, PEAT-in-CI, ML source separation, ASR transcript matching, LLM judgment calls) are not deterministic with today's tooling. Resolution: the governance **meta-rule** — Floor is reserved for checks that are automatable, deterministic, and unwaivable-or-90-day-waivable; importance without automatability goes to Target with a human-review hook, ships report-only, and is promoted only after passing the determinism protocol for a full release cycle. The spec specifies algorithms, not GUI tools.

**9. Asymmetric persistence vs user promises.** "Refusal never expires, consent expires with the session" is right as a default and wrong as an absolute — silently discarding an explicit "sound on" choice is itself a broken promise. Resolution: the **three-state consent choice** at the moment of enabling (Always allow / This session only, default / Never), with refusals permanently sticky. The system keeps every promise it lets the user make.

---

## 6. Anti-pattern index

Banned patterns, alphabetized and deduplicated across all eight lenses. Each fails at least one Floor or Target parameter.

- **ALL-CAPS passages** — destroys word shape; slows every reader, severely penalizes dyslexic readers.
- **App-install interstitial ("Open in app" door-slam)** — full-screen interruption before any value is delivered.
- **Attention-pulsing CTA (shake/glow/bounce loops)** — weaponizes the pre-attentive orienting reflex; unignorable by design.
- **Audit theater** — a point-in-time certification decays with the first deploy; unre-verified conformance is a memory, not a property.
- **Auto-advancing inputs and auto-submitting selects** — context change the user never requested; punishes typo correction.
- **Auto-dismissing error messages** — makes the user's memory the system of record at the worst possible moment.
- **Auto-hiding sticky headers** — injects motion into every scroll direction change; makes the top of the page a moving target.
- **Auto-rotating carousel / hero slider** — motion plus mid-read content theft; ~1% interaction, 84% of it on slide one.
- **Autoplay-next with countdown overlay** — an attention-capture lever dressed as convenience; a ticking timer by another name.
- **Autoplaying background/ambient video** — the highest sensory cost per unit of information on the web; muted does not mean still.
- **Blocked paste (passwords, OTPs)** — forces error-prone transcription, the highest-load input mode available.
- **Burned-in-only captions** — locks out the users who most need to restyle size, contrast, and background.
- **Chat widget auto-open with preview, sound, and badge** — three uninvited attention grabs in one component.
- **"Click anywhere to enable sound" overlays** — converts an accidental click into audio consent.
- **Confetti/celebration animations on by default** — an unavoidable strobe of moving high-contrast particles; fine as opt-in.
- **Confirm-dialog theater (bare Yes/No, OK/Cancel)** — trains click-through and taxes every action with fear.
- **Confirmshaming decline copy** — emotional coercion at a decision point.
- **Cookie banner with buried reject** — a cognitive-load attack that manufactures consent from fatigue.
- **Countdown urgency timers / fake scarcity** — threat-response manipulation; FTC-actionable, Mathur-documented.
- **Cursor followers and particle/gradient ambient backgrounds** — permanent idle motion with zero informational content.
- **Custom scrollbars / wheel-speed overrides** — desynchronizes hand from viewport; the inner ear notices before the mind does.
- **Disabled submit as sole error feedback** — no path forward; the user must guess what the page wants.
- **Div-with-onClick pseudo-buttons** — looks interactive, fails keyboard and AT contracts.
- **Edge-to-edge paragraphs (>75 ch)** — breaks return-sweep tracking; reads as a wall of text.
- **Entry interstitial / newsletter modal on load** — demands commitment before delivering any value.
- **Exit-intent popup** — punishes the act of leaving; converts navigation into confrontation.
- **Favicon/title-bar flashing or count-flipping** — off-canvas attention capture no WCAG criterion addresses.
- **Focus stealing (late-loading autofocus, mid-typing grabs)** — discards working state without consent.
- **Forced brand theme (ignoring `prefers-color-scheme`)** — treats the user's sensory needs as a brand-consistency problem.
- **Gray-on-gray minimalism (sub-Lc-75 body text)** — trades everyone's legibility for aesthetic restraint.
- **Hairline type (weights 100–300 body text)** — below stroke reliability on real screens; universal squinting.
- **Hover-only menus and hover-revealed actions** — invisible to keyboard and touch; demands sustained motor precision.
- **Hover-to-preview video (the tile ambush)** — turns browsing itself into a motion trigger.
- **Infinite logo marquee / news ticker** — unstoppable peripheral motion the eye must re-suppress on every fixation.
- **Infinite scroll on goal-directed content** — removes endpoints, breaks Back and the footer.
- **Justified body text** — rivers of whitespace that break saccade planning.
- **Loudness roulette (ads/stingers hotter than program)** — the pattern broadcast regulators had to ban.
- **Mascot-voice/idiomatic system messages ("Whoops! Something went sideways!")** — costs literal processors the meaning and everyone the diagnosis.
- **Maximum-contrast fallacy (#000-on-#FFF "for accessibility")** — induces halation and glare; contrast is a band, not a virtue to maximize.
- **Music beds under spoken instruction** — measurably degrades comprehension for everyone; fully blocks APD listeners.
- **Neon flood (full-bleed high-chroma backgrounds)** — spends the entire salience budget on decoration.
- **"N people are viewing" tickers** — fabricated ambient anxiety with a DOM mutation loop.
- **Notification chimes on by default** — ships a startle response to 100% of users for the sender's metrics.
- **Notification permission prompt on page load** — the highest-interrupt system UI, fired with zero earned context.
- **Overlay absolution (accessibility overlay widgets as compliance)** — removes no motion, adds a floating attention magnet, rejected by the users it claims to serve.
- **Parallax, scroll-jacking, scrollytelling takeovers** — decouples visual motion from vestibular prediction; the canonical web motion-sickness trigger.
- **Placeholder-as-label** — the instruction vanishes the moment the user acts on it; a designed memory test.
- **PRM-only safety** — shipping strobe by default and hiding the safe experience behind a media query fewer than 2% of users have set.
- **pushState stuffing / Back-button trapping** — breaks the universal escape hatch; a dead Back press teaches captivity.
- **Pulsing badges, dots, and "live" indicators** — sub-seizure-threshold flashing that commandeers attention indefinitely.
- **Re-asking for data already provided in-session** — outsources system state to the user's working memory.
- **Red-dot farming (marketing badges, unclearable badges)** — a slot-machine reinforcement schedule wearing a UI costume.
- **Score laundering ("Lighthouse 100" as sensory proof)** — neither tool measures motion, flash, autoplay, or interruption.
- **Scroll-triggered reveal with `opacity: 0` gates** — holds content hostage to the motion system; breaks with JS off.
- **Self-certifying agent** — an AI that builds the UI and approves its own gate report.
- **Shimmer skeletons under reduced motion** — a loading effect that outlives its excuse.
- **Spinner-flash on sub-400 ms responses** — adds perceived latency and a blink to fast interactions.
- **Sticky sandwich (fixed header + fixed footer + cookie bar)** — shrinks the stable reading viewport below usability.
- **Streak-loss / expiring-points mechanics** — loss-aversion anxiety levers; streaks pause, they do not reset.
- **Synonym drift (Remove/Delete/Trash for one operation)** — silently invalidates the user's learned model.
- **Text-on-texture without a solid scrim** — passes average contrast while failing at the worst pixel.
- **Toast storm** — serial interruptions that each trigger an orienting response; information coalesces, it does not queue-flood.
- **Token reduced-motion support (shorter but still looping)** — "reduced" read as "slightly less" is compliance theater; loops must stop.
- **Transcript-as-PDF / transcript behind an email gate** — the accessibility artifact made inaccessible.
- **Waiver rot** — "temporary" exceptions with no owner or expiry that become policy by inertia; every dead gate died this way.
- **White flash (light FOUC in a dark session)** — a physical jolt for photophobic users, an irritation for everyone.
- **Zebra glare (high-contrast alternating rows)** — the literal grating described in pattern-glare research.

---

## 7. The Gate protocol: operating it

### 7.1 At design review

1. Every proposed animation, media element, live region, or exception is entered in the **sensory manifest** (SG-GOV-06) with a purpose from the closed enum and a named human approver. No manifest entry, no build.
2. The designated **sensory reviewer** (lived experience or training, per 3.3) approves motion/media changes before implementation. Pre-approved orientation templates skip the review cycle; everything else escalates.
3. New views are classified by template archetype (prose / dense-app / media) in the scope declaration, which selects the applicable budgets.
4. Copy for task paths goes through the reading-level and idiom-lexicon lint at authoring time, not merge time.

### 7.2 At PR / CI: the agentic check catalog

Machine-checkable assertions an agent runs on every UI diff, grouped by battery. All thresholds import from the constants registry; all results emit to the gate report keyed by check ID.

**Stillness and motion**
- Reduced-motion parity: emulate reduce; `getAnimations()` contains only opacity/color ≤200 ms; content census equals default render (SG-GOV-01).
- Zero autonomous motion: `getAnimations()` empty of unallowlisted entries at load-idle, +5 s, +30 s; CDP timer instrumentation for style-mutating callbacks (SG-GOV-02).
- Idle stillness: 30 s idle; screenshots t+2/t+15/t+30 pixel-identical outside manifest exemptions; MutationObserver clean (SG-MOT-07).
- Static CSS lint: no duration >400 ms, no infinite iteration outside allowlist, properties within {opacity, transform, color, background-color}, no `animation-timeline: scroll()/view()`, 100% PRM guard coverage (SG-GOV-05, SG-MOT-06/08/09).
- Hover-sweep: sibling rects unchanged, scale ≤1.05, transitions ≤150 ms, hover CLS 0 (SG-MOT-11).
- Concurrency: running animations ≤1 (or one declared stagger group), all within 500 ms of input (SG-MOT-10).
- Scroll integrity: `scrollBy` delta exact; no preventDefault wheel/touch on document; no mandatory full-viewport snap; no pointer/tilt-driven transforms (SG-MOT-04/06).
- Paint-activity probe: framebuffer hashes of canvas/WebGL/media regions static at idle outside user-initiated players (SG-MOT-06).

**Flash and media**
- Flash analysis: asset-ingest luminance-delta scan per PR (unwaivable); zero general/red-flash findings (SG-GOV-03).
- Autoplay audit: no `[autoplay]`/`marquee`/`blink`; all media paused at idle; `play()` never pre-gesture; no multi-frame image bytes pre-gesture (SG-GOV-04).
- Silence assertion: 30 s scroll/hover-only per route with autoplay policy disabled — no audible output, AudioContexts suspended (SG-MED-01).
- Caption/transcript presence: tracks exist for speech video; transcript region or labeled link per media URL (SG-MED-04/06).
- Loudness gate: ffmpeg ebur128 over shipped assets against the LUFS/dBTP/spread budgets (SG-MED-07).
- Haptics guard: zero `vibrate()` pre-opt-in; patterns ≤500 ms (SG-MED-10).

**Interruption and attention**
- Overlay census: every dialog/high-z overlay satisfies the provenance rule; concurrent ≤1; zero unsolicited in scripted sessions (SG-ATT-01, SG-INT-08).
- Toast contract: visible count ≤1; alert-role persistence; status-role timers ≥5 s with log entries (SG-ATT-02).
- Permission guard: every permission API call has `userActivation.isActive === true` (SG-ATT-04).
- Countdown/urgency: no sub-60 s text mutation in deadline components; two-session timestamp identity; no `Math.random` scarcity (SG-ATT-06).
- Consent parity: reject present first-layer; computed-style diff ≤10%; banner ≤25 vh; scroll unlocked; no re-prompt after rejection (SG-ATT-07).
- Badge/salience census: markers ≤2 per viewport, no looping animation; ≤1 primary CTA, ≤2 emphasized per the unified detector (SG-ATT-05/11).
- Embed facade: zero third-party embed/ad/chat bytes pre-click (SG-GOV-07).
- Scroll-end integrity: no tail-triggered fetch; footer reachable; endpoint cue on feeds (SG-ATT-08).
- Title/favicon monitor: zero timer-driven mutations, tab blurred, 60 s (SG-ATT-13).

**Layout, visual, typographic**
- CLS: ≤0.05 Floor / ≤0.02 Target per route; zero interactive-element shift post-interactive (SG-STD-05, SG-INT-13).
- Contrast band audit (no-preference emulation only) + user-preference-wins assertions per override mode (SG-VIS-01).
- Pure-white sweep; dark-theme L*/chroma bounds; dark-parity paint frames ≤ L* 40; dark-image dimming (SG-VIS-02/03/04/13).
- Chroma-area budget; pattern-glare static lint; zebra ΔL* ≤6 (SG-VIS-05/06).
- Typography: size/leading floors; 1.4.12 injection survival; 320 px reflow; no justify; caps/italic limits; measure ≤75 ch; scrim/backdrop-filter rule (SG-VIS-07–11).
- Preference-query matrix: distinct renders under all six signals; forced-colors controls visible; reduced-data byte drop; reduced-transparency opaque (SG-STD-02).
- Zoom re-verification at 200%/400% (SG-STD-11).

**Interaction and cognition**
- Tab-walk: focus stops = interactive set; indicator geometry/contrast/static; zero traps; no positive tabindex (SG-INT-02/03).
- Target sizes and gaps; pointer-cancellation dispatch test; touch-only hover-parity pass (SG-INT-04/05).
- Form audit: visible labels, autocomplete tokens, no paste blocking, invalid-submit preserves values with linked errors (SG-INT-09, SG-COG-04/07).
- History journey: exact URL retrace, scroll restoration, no dead Back press; find-in-page hit below the fold (SG-INT-10).
- Focus provenance: zero unattributed `activeElement` changes (SG-INT-11); SPA route-change contract (SG-INT-12).
- Flow walk: step indicators, declared counts, prerequisites match, back-preserves-data (SG-COG-10).
- Reading and language: scoped FK/sentence budgets, idiom lexicon (pinned version), heading hierarchy, link-text blocklist, ambiguous-date lint, abbreviation scan, pseudo-locale overflow (SG-COG-01/02/11/12/14).
- Baseline: axe-core WCAG 2.2 A/AA zero violations — a prerequisite, never sensory evidence (SG-STD-01).

**Gate mechanics**
- Manifest reconciliation: detected sensory surfaces ⊆ manifest; on non-empty diff, **halt and escalate — never self-register** (SG-GOV-06/09).
- Waiver validation: schema, expiry, unwaivable IDs, author ≠ approver, no agent identities (SG-GOV-08).
- Ratchet comparison: metrics ≤ baseline or matching exception event in the PR (SG-GOV-11).
- Report emission: gate-report.json against the schema; on any Floor failure, block and escalate (SG-GOV-10).

### 7.3 The pre-ship checklist for AI agents

Copy-paste contract. An agent shipping UI verifies every line or halts:

```text
SENSORY GATE — AGENT PRE-SHIP CHECKLIST (spec 0.1.0)
[ ] Reduced-motion emulation: zero running animations beyond opacity/color ≤200ms; no content lost
[ ] Default load: zero autonomous motion at load-idle, +5s, +30s (loading indicators allowlisted only)
[ ] Idle stillness: screenshots t+2/t+15/t+30 identical outside manifest exemptions
[ ] Zero autoplay: no [autoplay], no pre-gesture play(), no multi-frame images without click-to-play
[ ] Zero audible output in a 30s no-gesture session; AudioContexts suspended
[ ] Flash scan on all new/changed media assets: zero general-flash, zero red-flash
[ ] Scroll: scrollBy delta exact; no wheel/touch preventDefault; no scroll()/view() timelines
[ ] Overlays: none appear without trusted activation (≤500ms + userActivation.isActive)
[ ] Toasts: ≤1 visible; errors persistent and never toast-only
[ ] CLS ≤ registry budget; zero interactive-element shift after first-input opportunity
[ ] Contrast: body text within Lc 75–100 in default render; user-preference modes pass their own assertions
[ ] No text-align:justify; no all-caps >3 words; body ≥16px/1.5; 1.4.12 injection survives; 320px reflow
[ ] Tab-walk clean: all interactive elements reachable, visible static focus, zero traps, Escape exits
[ ] Forms: visible labels, autocomplete tokens, paste allowed, invalid submit preserves values
[ ] Back: one history entry per navigation; scroll restores; no dead press
[ ] New animations/media/live regions/exceptions ⊆ sensory manifest — if not: HALT, do not self-register
[ ] Waivers valid: none expired, none on unwaivable IDs, author ≠ approver, no agent identities
[ ] Ratchet: no sensory metric exceeds baseline without an approved exception in this PR
[ ] Gate report emitted and schema-valid; certifiedBy left blank for the human reviewer
ON ANY FAILURE: halt and escalate to the named human sensory reviewer. Do not waive.
Do not retry until green. Do not certify.
```

### 7.4 At release

1. **Human sensory sign-off** (3.3): the designated reviewer walks the release against the G2 checklist — heading-outline quality, caption/transcript accuracy, streak/gamification review, "does it feel calm" judgment items that CI cannot hold.
2. Gate report published with spec version, commit SHA, scope declaration, and report hash; `/.well-known/sensory-gate.json` updated.
3. Production canary armed for the new routes; claim auto-suspends on >24 h canary failure.
4. Public sensory conformance statement regenerated from the exceedance map.
5. At SG-Plus cadence: external pipeline audit and paid neurodivergent user sessions; findings triaged publicly.

### 7.5 Adoption path for existing products

The Gate is designed to be adopted incrementally without a rewrite. The recommended sequence:

1. **Baseline (week 1).** Run the Floor battery read-only against production. Do not fix anything yet; commit the results as the first `sensory-baseline.json`. Most teams are shocked by the motion inventory alone — that shock is the budget conversation you have been unable to start.
2. **Arm the ratchet (week 2).** Turn on SG-GOV-11 in report-only mode: no sensory metric may increase without a visible event. This stops the bleeding before any remediation starts and costs near zero.
3. **Kill the unwaivables (weeks 2–4).** Flash findings and audible autoplay first — the physical-harm category. These are typically few and cheap to fix (an asset re-encode, a removed stinger).
4. **Land the choke point (weeks 3–8).** Migrate motion behind the single reduced-motion-first gate (SG-MOT-01) and reach 100% static guard coverage (SG-GOV-05). This is the largest single engineering task and the one that makes every later fix cheap. Muted-autoplay debt goes onto 90-day waivers with named owners — visible, expiring, and honest.
5. **Floor claim.** When the Floor battery passes on all covered routes with a signed scope declaration, claim SG-Floor. Publish the gate report even if imperfect: a versioned honest report beats an aspirational badge.
6. **Target campaign (quarterly cadence).** Work the Target set by cost order — the constants are chosen so most checks are computed-style assertions, not redesigns. Stand up the sensory manifest, the unified preference surface, the toast contract, and the human review. Claim the Sensory Gate Pass when the arithmetic in 3.2 holds.
7. **Plus, when it means something.** External audit and paid neurodivergent testing are the point at which the badge stops describing your pipeline and starts describing your users' experience. Budget for participants properly; that line item is the tier.

A team that stops permanently at step 5 has still removed the seizure risk, the audio ambush, the autoplay tax, and the interruption attacks — which is more than most of the web has done.

---

## 8. Open questions for public comment

This is a draft, and the roundtable left real questions open. Comment is specifically invited on the following before 0.2.0.

1. **The Lc ~100 halation ceiling.** The visual-stress literature establishes the phenomenon, not a precise APCA cutoff. Should the ceiling sit at 95, 100, or 105? Validation with astigmatic and Irlen-screened participants is planned for G3 testing; interim field data is welcome.
2. **Cycles-per-degree device bands.** The 8–30 px pattern-glare danger band assumes ~60 px/degree desktop viewing. Should the spec define per-device-class bands (desktop/tablet/phone) or keep a single conservative envelope?
3. **Per-locale readability metrics.** Which metric-per-language pairs should the localization registry (SG-STD-10) seed with, and who maintains the banned-idiom lexicon's localization forks in cultures where directness itself reads differently?
4. **A "Sensory-Policy" platform primitive.** Post-ship content (CMS, tags, ad creative) is governed here by canary and author-gates (SG-GOV-13), but the logical answer is a CSP-style motion/audio policy header the browser enforces. Should this spec formally propose one?
5. **Full-field crossfades.** The ΔL* ≤15 crossfade bound is [judgment]. Are large full-viewport opacity crossfades genuinely vestibular-safe at any delta, or do whole-field luminance ramps need their own researched budget?
6. **Session and budget boundaries in SPAs.** The normative session definition (one origin, <30 min gaps) is workable but untested against long-lived PWAs, kiosks, and embedded webviews. Counter-proposals welcome.
7. **Urgency attestation.** Is a signed business-owner attestation (SG-ATT-06) strong enough for scarcity-truth claims, or should the Gate require a machine-readable attestation endpoint (signed inventory/deadline) before any urgency UI may render?
8. **Certification-mark posture.** Should "Sensory Gate Pass" become a registered certification mark with published revocation rules, and what liability should attach to a false self-certified claim?
9. **Undo and retention law.** The irreversible-action taxonomy (SG-COG-08) needs review against payment, records-retention, and consent-of-record regimes across jurisdictions so ordinary deletes cannot be smuggled into the confirm bucket — and so the undo promise is never legally hollow.
10. **Earcon loudness.** LUFS is defined for program audio, not 200 ms cues; the −20 LUFS-equivalent earcon budget is provisional. Audio engineers are invited to propose a defensible short-term measurement for UI sounds.

---

## 9. Appendix A — Standards mapping

Summary mapping of spec sections to WCAG 2.2 and COGA, with the exceedance stated. The full SC-by-SC machine-readable map is a separate normative artifact (SG-STD-06); this table is its prose digest.

**The promoted AAA subset** (optional in WCAG 2.2, normative in this specification):

| SC | Name | WCAG level | Gate tier |
| --- | --- | --- | --- |
| 2.3.2 | Three Flashes | AAA | Floor (unwaivable, any size) |
| 2.3.3 | Animation from Interactions | AAA | Floor (static is the default build) |
| 2.2.3 | No Timing | AAA | Floor for core flows |
| 2.2.4 | Interruptions | AAA | Floor (budget = zero self-initiated) |
| 3.2.5 | Change on Request | AAA | Floor |
| 1.4.6 | Contrast (Enhanced), body text | AAA | Target (as the floor side of the band) |

| Spec section | Primary WCAG 2.2 SC (level) | COGA | Where the Gate exceeds the standard |
| --- | --- | --- | --- |
| SG-MOT Motion & vestibular | 2.2.2 (A); 2.3.1 (A); 2.3.2 (AAA); 2.3.3 (AAA); 3.2.5 (AAA) | Avoid distractions | 2.2.2 permits 5 s motion + pause control → Gate permits zero autoplay; 2.3.1's area/threshold carve-outs → AAA flash ban at any size plus a 1 Hz oscillation cap; 2.3.3 requires disableable motion → Gate makes static the default build; adds scroll-integrity, concurrency, displacement, idle-stillness, and whole-field-luminance rules WCAG lacks entirely |
| SG-VIS Visual & typographic | 1.4.3 (AA); 1.4.6 (AAA); 1.4.8 (AAA); 1.4.4/1.4.10/1.4.11/1.4.12 (AA); 1.4.5/1.4.9 (AA/AAA); 1.4.1 (A) | Clear layout; user control of presentation | WCAG specifies contrast minima only → Gate adds a ceiling (halation band); adds pattern-glare (spatial-frequency) rules, chroma-area budgets, pure-white bans, dark-theme bounds, and translucency rules no standard covers; 1.4.8 AAA adopted as floor for justification/all-caps |
| SG-COG Cognitive load & language | 3.1.3/3.1.4/3.1.5 (AAA); 3.2.1–3.2.6 (A/AA/AAA); 3.3.1–3.3.8 (A/AA/AAA); 2.2.1/2.2.3/2.2.6 (A/AAA); 1.3.5 (AA) | Objectives 3, 4, 5, 6 | AAA criteria (3.2.5, 2.2.3, 2.2.6, 3.1.5 mechanism) held normative; adds choice budgets, task-cost disclosure, undo-over-confirm, date/abbreviation literalism, streaming-text and localization-survival rules with no WCAG counterpart |
| SG-INT Navigation, focus & interaction | 2.1.1/2.1.2/2.1.4 (A); 2.4.3/2.4.7 (A/AA); 2.4.11/2.4.12/2.4.13 (AA/AAA); 2.5.1–2.5.8 (A/AA/AAA); 1.4.13 (AA) | Familiar, consistent design | 2.4.12/2.4.13 AAA at Target plus a static-indicator rule no standard has; 2.5.2 exceeded by full pointer cancellation; 2.5.5 AAA at Target; adds sticky-chrome budgets, back/history integrity, SPA focus contract, and the provenance rule (an oracle for "user-initiated" WCAG never defines) |
| SG-MED Sound & media | 1.4.2 (A); 1.2.1–1.2.8 (A/AA/AAA); 1.4.7 (AAA); 2.2.2 (A) | Avoid distraction | 1.4.2's 3 s audio allowance → zero, unwaivable, plus attack-envelope ramps; 1.4.7 AAA adopted for first-party media; adds loudness normalization (EBU R128/BS.1770 — a domain where WCAG is silent), caption rendering bounds, silent-by-default earcons, haptic consent |
| SG-ATT Attention & interruption | 2.2.1/2.2.4 (A/AAA); 3.2.5 (AAA); 1.4.2 (A) | Objective 3 (help users focus) | 2.2.4 permits postponable interruptions → Gate budget is zero self-initiated; adds urgency-honesty, consent-parity (EDPB), badge budgets, infinite-scroll, chat-widget, title/favicon, and dark-pattern rules that no accessibility standard touches |
| SG-STD Standards mapping | Whole of WCAG 2.2 A/AA + promoted AAA subset | Entire Note, operationalized | The exceedance map itself: per-SC falsifiability, machine-readable, with EN 301 549 / ADA / EAA informative columns; constants registry; localization and zoom-state re-verification beyond any SC |
| SG-GOV Measurement & governance | (Process layer; no direct SC) | — | Nothing comparable exists in WCAG, EN 301 549, or COGA: per-change runtime gating, sensory manifest, expiring waivers, unwaivable harm checks, regression ratchet, agent non-self-certification, production canary, versioned hash-anchored conformance |

Informative regulatory columns in the full map: EN 301 549 v3.2.1 clause 9 (harmonized to WCAG 2.1 AA); US DOJ ADA Title II rule (2024, WCAG 2.1 AA); EU Directive 2019/882 (European Accessibility Act). Conformance to this specification is designed to strictly imply the WCAG-level obligations those frameworks reference; it does not by itself constitute legal compliance (see Disclaimers).

---

## 10. Appendix B — Canonical constants registry (v0.1.0)

The single source of truth for every shared numeric value. Checks import these by reference (`sensory-gate-tokens.json`); a literal threshold in a check implementation that bypasses this registry is itself a CI failure (SG-STD-07). Provenance: **[E]** evidence-backed, **[J]** stated judgment pending validation.

| Key | Value | Tier binding | Provenance |
| --- | --- | --- | --- |
| `motion.prm.fade.maxDuration` | 200 ms, opacity/color only | Floor | [J] — harmonized from 150/200/250 ms drift; G3 validation scheduled |
| `motion.feedback.duration` | 100–250 ms; hard fail >400 ms | Target | [E/J] — causality-feedback range; 400 ms cap [J] |
| `motion.crossfade.fullView.maxDuration` | 500 ms, ΔL* ≤15 between states | Target | [J] |
| `motion.wholeField.luminanceStep` | >ΔL* 30 requires 150–250 ms fade | Target | [J] |
| `motion.displacement.max` | 100 px or 25% of element, lesser | Target | [E] — WCAG 2.3.3 research base (small object, short path) |
| `motion.scale.range` | 0.97–1.05 | Target | [J] |
| `motion.concurrency.max` | 1 (or one stagger group ≤5, one trigger) | Target | [J] |
| `motion.idle.window` | still by t+5 s; probe at t+2/t+15/t+30 s | Target | [J] |
| `motion.oscillation.cap` | no >5%-viewport element >10% luminance above 1 Hz | Floor | [J] — below-seizure-threshold comfort bound |
| `flash.general` | <3 opposing transients per rolling 1 s, any size; no red flash | Floor (unwaivable) | [E] — WCAG 2.3.2; Harding & Jeavons |
| `flash.captureRate` | ≥60 fps on-page; native rate for assets | Floor | [E] — Nyquist coverage of the risk band |
| `layout.cls.floor` / `layout.cls.target` | 0.05 / 0.02 (30 s no-input trace) | Floor / Target | [J] — 2×/5× stricter than CWV "good" |
| `layout.interactiveShift` | 0 after first-input opportunity | All tiers | [E] — misclick evidence behind CWV CLS |
| `provenance.window` | ≤500 ms from trusted event + `userActivation.isActive` | All tiers | [J] — bounded for async frameworks |
| `contrast.body.band` | Lc 75–100 (design zone 80–95); large text Lc ≥60 | Target (floor side Floor) | Floor [E] — APCA/WCAG; ceiling [J] |
| `surface.light.maxLightness` | L* ≤97; reading surfaces L* 92–96 | Target | [J] — glare literature, cutoff unpublished |
| `surface.dark.range` / `text.dark.range` | L* 8–18 / L* 85–93, OKLCH C ≤0.03 | Target | [J] |
| `chroma.area.budget` | C ≤0.04 ≥10% viewport; ≤0.09 at 1–10%; C >0.15 ≤10% total area | Target | [J] — extends Fernandez & Wilkins |
| `pattern.glare.band` | period 8–30 px with stop ΔL* >25 banned | Floor (static lint) | [E] — Wilkins ~3 cpd peak; px mapping [J] |
| `zebra.rowDelta` | ΔL* ≤6 (skeletons included) | Target | [J] |
| `type.base` | ≥16 px, line-height ≥1.5, weight ≥400 <18 px, measure 45–75 ch | Floor (measure Target) | [E] — legibility literature |
| `sticky.chrome.budget` | ≤15% viewport; ≤64 px under 700 px; 25% during consent state | Target | [J] |
| `target.size` | 24 px Floor (SC 2.5.8) / 24 no-exemption + 44 primary + 8 px gaps Target | Floor/Target | [E] — WCAG 2.5.8/2.5.5 |
| `toast.rules` | ≤1 visible; info ≥5 s + log; actionable ≥20 s; errors never auto-dismiss | Target | [J] |
| `undo.window` | ≥20 s or until dismissal/navigation | Target | [J] — aligned to actionable-toast bound |
| `interruption.selfInitiated` | 0 per session (session: one origin, <30 min gaps) | Floor | [E] — interruption-cost research; session def [J] |
| `badge.viewport.max` / `emphasis.viewport.max` | 2 / 1 primary + 2 emphasized | Target | [J] — operationalizes COGA Objective 3 |
| `consent.banner.maxHeight` | ≤25 vh, scroll never locked | Floor | [E] — EDPB parity guidance; height [J] |
| `audio.loudness` | −16 LUFS ±1; TP ≤ −1 dBTP; segment Δ ≤2 LU; catalog spread ≤2 LU | Target | [E] — BS.1770/R128/AES |
| `audio.speechBed.delta` | ≥20 dB (stems); <15 dB flags review | Target | [E] — WCAG 1.4.7 |
| `audio.attack.ramp` | 100–200 ms fade-in; ≥50 ms fade-out | Floor | [J] — startle rise-time dependence |
| `earcon.budget` | ≤400 ms; ≥5 s same-category interval; ~−20 LUFS-eq | Floor | [J] — no published earcon standard |
| `haptics.pattern` | pulse ≤200 ms; total ≤500 ms; no repeats | Floor | [J] — platform HIG provisional |
| `caption.budget` | ≤2 lines, ≤37 chars/line, ≤160–180 wpm, sync ±0.3 s | Target | [E] — BBC Subtitle Guidelines |
| `reading.taskPath` | FK ≤9 Floor / ≤8 Target; sentences ≤15 mean / 25 max | Floor/Target | [E] — plain-language evidence base; scope [J] |
| `waiver.maxAge` | 90 days; author ≠ approver; flash and audible autoplay unwaivable | Floor | [J] — governance judgment |
| `whitespace.prose.min` | ≥30% viewport (prose templates only; report-only elsewhere) | Target | [J] — uncalibrated; ratchet-governed for dense templates |

---

## 11. Appendix C — Glossary

- **APCA / Lc** — Accessible Perceptual Contrast Algorithm (WCAG 3 draft candidate); Lc is its lightness-contrast value. The Gate uses APCA alongside WCAG 2.x ratios.
- **Calm mode** — the in-page three-state motion control (Full / Reduced / None) within the unified sensory-preference surface.
- **Choke point** — the single architectural gate (tokens + one media-query/data-attribute check) through which all motion flows, making budgets statically provable.
- **Facade** — a static, click-to-load stand-in for a third-party embed; no vendor bytes load before the user's gesture.
- **Halation** — the perceived glow/blur of high-contrast glyph edges, worst in dark adaptation and with astigmatism; the reason contrast has a ceiling.
- **Idle stillness** — the testable property that a page is pixel-static N seconds after the last input, outside registered exemptions.
- **LUFS / dBTP** — loudness units (ITU-R BS.1770) and true-peak decibels; the units of the audio budgets.
- **Pattern glare** — visual discomfort, distortion, or migraine triggered by high-contrast periodic patterns near ~3 cycles/degree.
- **PRM** — `prefers-reduced-motion`, the OS-level reduced-motion signal. Its absence is unknown, not consent.
- **Provenance rule** — the canonical test for "user-initiated": within 500 ms of a trusted event with `navigator.userActivation.isActive` true.
- **Ratchet** — the committed per-route baseline of sensory metrics that may only decrease or hold without an explicit exception event.
- **Sensory manifest** — the single version-controlled registry of every approved exception (motion, live regions, loading indicators, media, down-event cases), with purpose, owner, and expiry.
- **Sensory tax** — the involuntary cost (attention, working memory, physiological stress) an interface charges before delivering value.
- **Tier (SG-Floor / SG-Target / SG-Plus)** — see Conformance model. "Sensory Gate Pass" is the SG-Target claim.
- **Vection / vestibular trigger** — illusory self-motion caused by large-field visual motion decoupled from body motion; the mechanism behind parallax-induced nausea.
- **Waiver** — a structured, expiring (≤90 days), human-owned exception to a failing check; never available for flash or audible autoplay.

---

## 12. Appendix D — References

Citations used by the roundtable, deduplicated. Where a source was cited generically, it is listed generically rather than invented in detail.

**Standards and formal guidance**
- W3C, Web Content Accessibility Guidelines (WCAG) 2.2.
- W3C, Making Content Usable for People with Cognitive and Learning Disabilities (COGA Group Note, 2021).
- W3C CSS Media Queries Level 5 (`prefers-reduced-motion`, `prefers-contrast`, `prefers-color-scheme`, `prefers-reduced-data`, `prefers-reduced-transparency`); CSS Color Adjustment Level 1 (`forced-colors`).
- APCA (Accessible Perceptual Contrast Algorithm), WCAG 3.0 Working Drafts; Bridge-PCA for WCAG 2.x compatibility.
- W3C ARIA Authoring Practices Guide (APG); W3C Media Session API.
- EN 301 549 v3.2.1 (EU accessibility standard, clause 9).
- EU Directive 2019/882 (European Accessibility Act); EU Digital Services Act, Art. 25.
- US DOJ ADA Title II web accessibility rule (2024).
- EDPB Guidelines 03/2022 on deceptive design patterns.
- FTC Staff Report, "Bringing Dark Patterns to Light" (2022).
- ISO 9241-391:2016 (image content to reduce photosensitive seizures).
- ISO 24495-1:2023 Plain Language; PlainLanguage.gov federal guidelines; ISO 8601.
- ITU-R BS.1770-4 (loudness measurement); EBU R128; AES TD1004.1.15-10; ATSC A/85 RP and the US CALM Act.
- BBC Subtitle Guidelines.
- Coalition for Better Ads, Better Ads Standards; Google intrusive-interstitial penalty (2017); Chrome/Firefox quieter permission UI.
- Core Web Vitals, Cumulative Layout Shift definition.
- Trace Center, Photosensitive Epilepsy Analysis Tool (PEAT) methodology.

**Research**
- Agrawal Y. et al., "Disorders of Balance and Vestibular Function in US Adults," Archives of Internal Medicine (2009).
- Bailey & Konstan (2006), on-task interruption cost and error rates.
- Bederson & Boltman (1999), animation and spatial understanding.
- Benway (1998), banner blindness.
- Cowan, N. (2001), "The magical number 4 in short-term memory."
- Dyson & Haselgrove (2001), line length and reading from screen.
- Fernandez & Wilkins (2008), "Uncomfortable images in art and nature," Perception.
- Harding & Jeavons, Photosensitive Epilepsy (1994).
- Hick–Hyman law (choice reaction time).
- Fitts's law (target acquisition).
- Jastreboff & Jastreboff, misophonia / decreased sound tolerance literature.
- Legge & Bigelow (2011), print size and reading.
- Leroy (2009), attention residue from task interruption.
- Mark, Gudith & Klocke, "The Cost of Interrupted Work: More Speed and Stress," CHI 2008.
- Mathur et al., "Dark Patterns at Scale," CSCW 2019.
- Meares (1980) / Irlen, visual stress and tinting literature.
- O'Connor, K. (2012), "Auditory processing in autism spectrum disorder: A review," Neuroscience & Biobehavioral Reviews.
- Rello & Baeza-Yates (2013), "Good fonts for dyslexia," ASSETS.
- Simola et al. (2011), animated ads and involuntary attention capture.
- Sweller, J. (1988), Cognitive Load Theory (extraneous vs intrinsic load).
- Tversky, Morrison & Bétrancourt (2002), "Animation: can it facilitate?"
- Ward, Duke, Gneezy & Bos, "Brain Drain," JACR 2017.
- Wilkins et al. (1984), "A neurological basis for visual discomfort," Brain; Wilkins (1995), Visual Stress.

**Practitioner sources**
- Baymard Institute, checkout and form-field research.
- British Dyslexia Association, Dyslexia Style Guide.
- Bringhurst, The Elements of Typographic Style.
- Craig, J., "Responsive Design for Motion," WebKit blog (2017).
- Head, V., "Designing Safer Web Animation for Motion Sensitivity," A List Apart (2015).
- Nielsen Norman Group: carousel usability, scanning patterns (F-pattern, layer-cake), back-button usage; Nielsen's usability heuristics.
- Runyon, E. (Notre Dame), carousel interaction telemetry.
- Vestibular Disorders Association (VeDA), guidance on screen-induced dizziness.

---

*Sensory Gate — Build TBD, buildtbd.com. Version 0.1.0, draft for public comment, 2026-07-27.*
