# The 9 aesthetic prompts (detailed)

Each prompt below is complete on its own: the person pastes it into Claude (or any AI site builder), fills in the four [brackets] at the top, and gets one finished homepage. They're built from what actually worked when Claude made the nine example sites in the reel (exact fonts, hex colours, layout moves, intros), plus a strict anti-AI-slop rule set.

**The gold standard: Awwwards Site of the Day.** Every prompt ends with the same standards block, built on how the Awwwards jury actually scores sites (Design 40%, Usability 30%, Creativity 20%, Content 10%). It makes the AI set up a design system first, hit concrete craft, accessibility and performance bars, and then judge its own page like a harsh juror, fixing problems until it scores 9 out of 10 (Site of the Day level) with no category under 8.5. On that scale, 7 is solid professional work that nobody remembers.

Length: 4,500 to 5,100 characters each. That's longer than one Instagram DM allows (1,000), so send them as a link (see the end of this file).

---

## 1. Liquid glass

```
You are an award-level web designer. Build my homepage in Apple's Liquid Glass style.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Light, bright and optimistic. Never dark.
- Background: a vivid "wallpaper" of soft, overlapping colour fields (orange #FF9A3D, pink #FF5FA2, blue #3AA0FF, teal #2FD3B4) that reads like a blurred photo of colour, with flowing ribbon shapes. Not glowing blobs on black.
- Glass panels on top: thick, wet-looking glass. backdrop-filter blur(24px) saturate(1.8), a white fill around 18 to 30% opacity, a bright specular highlight along the top edge, a soft inner shadow and slightly lensed edges. Rounded 28 to 36px.
- Type: the system font stack (-apple-system, "SF Pro Display", Helvetica Neue). One huge, tight headline (around 120px, -0.04em tracking). Set the second line in white "glass type" against the colour behind it.
- Accent: iOS blue #0A7CFF for the single primary button only.

LAYOUT
1. A floating glass nav pill (logo, 4 links, primary button).
2. Hero: headline and one plain-English sentence on the left; a glass product panel on the right showing my real product UI with real-looking data (list rows, statuses, avatars). Add one small floating glass "notification" card overlapping the panel.
3. Three feature tiles in glass, each with a tiny working UI snippet, not an icon.
4. A closing CTA band, then a minimal footer.

SIGNATURE MOVE
A single round glass "lens" bubble that magnifies what's behind it, resting on the corner of the product panel.

PAGE-LOAD INTRO (2.5 s, then still)
The wallpaper blooms from washed-out to full colour; glass panels condense in (from slightly larger and blurred to crisp); a glint sweeps across each panel's top edge; the nav pill drops in with a small spring; the lens drifts in last. Respect prefers-reduced-motion.

DO NOT
- Purple-to-blue gradient text, glowing orbs, dark glassmorphism over flat black
- Emoji, sparkle icons, a "New" pill above the headline
- Three identical icon cards, invented stats, fake testimonials or logo walls
- Inter, Space Grotesk or Instrument Serif
- Em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 2. Neo-brutalism

```
You are an award-level web designer. Build my homepage in a neo-brutalist style (the Gumroad / Figma Community school).

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Background: warm cream #FFF3DC with a faint dot grid.
- Every element gets a 3px solid black (#0D0D0D) border and a hard, flat offset shadow: 6px 6px 0 #0D0D0D, no blur. Buttons press down (the shadow shrinks) on :active.
- Loud flat colour blocks, no gradients: hot pink #FF4FA3, lime #B8F23C, yellow #FFD83D, cobalt #2F5BFF, orange #FF7A1A.
- Type: Archivo Black for the headline (very large, tight), Bricolage Grotesque 500/700 for body, DM Mono for small labels in caps.
- Corners: 10 to 14px radius, consistent everywhere.

LAYOUT
1. A thick-bordered nav bar with the active link in a yellow pill.
2. Hero: the first headline line in black, the second line sitting inside a lime slab tilted about -2 degrees with its own border and shadow. One plain sentence and two pressable buttons.
3. On the right, my real product shown as a cobalt panel with chunky outlined cards (for example a kanban: To do / Doing / Done with real-sounding tasks).
4. Stickers: 2 or 3 small rotated labels stuck onto the hero (a real fact about my product, never an invented number).
5. Features as big coloured blocks of unequal sizes, then a black CTA block, then the footer.

SIGNATURE MOVE
The tilted lime slab behind the second headline line, repeated once more on the closing CTA.

PAGE-LOAD INTRO (2.3 s, then still)
Things slam in under gravity: blocks drop and land with a hard bounce, each shadow "stamps" out from 0 offset as it lands, the slab slaps on tilted and wobbles to rest, the cards get thrown onto the board one by one, and the stickers squash on last. Respect prefers-reduced-motion.

DO NOT
- Gradients, blur, glassmorphism, soft drop shadows
- Emoji, sparkle icons, a "New" pill
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, fake logo walls
- Em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 3. Dot matrix

```
You are an award-level web designer. Build my homepage in a dot-matrix style: Nothing Phone meets an airport departure board.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Near-black background #0A0A0A with a very faint dot grid over the whole page.
- ONE signal colour only: Nothing red #FF2A1F. Everything else is off-white #F2F2EE and greys (#8C8C88, #262626).
- Headline: the "Doto" Google font at heavy weight with its roundness axis at maximum, so every letter is built from round LED dots. Set the key word in red.
- Everything else: JetBrains Mono, small sizes, wide letter-spacing, uppercase labels.
- A red halftone dot field (dots that grow toward its centre) behind the hero's right side.

LAYOUT
1. A thin nav: dot-matrix logo, numbered links ("01 FEATURES"), a red pill button.
2. A status strip under the nav ("SYSTEM NOMINAL / ALL PLANS UPDATING" style, written about my product).
3. Hero: the giant dot headline across two lines, a short mono paragraph, two buttons.
4. My product as a DEPARTURES board: rows with a code, my real features or tasks in amber dot type, and a status column (BOARDING / DELAYED / ON TIME) mapped to real states in my product.
5. Features as numbered mono spec rows with thin dividers, then the CTA and footer.

SIGNATURE MOVE
The departure board, with one status blinking red.

PAGE-LOAD INTRO (2.5 s, then still)
An LED board booting: the dot grid fades up, the headline lights up letter by letter left to right with a brief overbright flicker, the red word lights last, the halftone ripples out from its centre, and the mono labels type on. Respect prefers-reduced-motion.

DO NOT
- A second accent colour, gradients, glow effects, glassmorphism
- Emoji or sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats or fake logos
- Em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 4. Mesh gradient

```
You are an award-level web designer. Build my homepage around a mesh-gradient hero of Stripe-level quality.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- A light page. The hero is a big rounded canvas (radius 28px, inset from the page edges) filled with a rich, smooth mesh built from 6 to 8 overlapping radial gradients: butter #FFE29A, apricot #FF8A5C, coral #FF6B55, a touch of rose, and ONE deep teal pool #0F5C5E in a lower corner for depth. NOT purple or blue.
- The colour pools drift very slowly (a 20 to 30 s CSS loop). Add a faint grain layer so the gradient never bands.
- Type: Manrope. Near-black ink #1A1512, a huge tight headline (around 120px, -0.045em), warm grey body #5B4F47.
- Buttons: a black pill for the main action, a cream pill for the secondary one.

LAYOUT
1. Nav inside the mesh canvas: logo, 4 links, black pill button.
2. Hero: the headline and one sentence on the left; on the right, my real product as a clean white card floating on the mesh and tilted about -1.6 degrees (for example a kanban with real-sounding tasks, tags and avatars).
3. Wordmarks of real customers along the bottom of the canvas, only if they're real. Otherwise leave that space empty.
4. A second, smaller mesh band, tilted, holding 3 or 4 real numbers about my product.
5. Features in plain white sections with lots of whitespace, then the CTA and footer.

SIGNATURE MOVE
The deep teal pool sitting under the warm colours: it makes the mesh look expensive instead of pastel.

PAGE-LOAD INTRO (2.5 s, then the slow drift)
The canvas starts as one flat peach; a soft blob of colour blooms out from the centre and each pool drifts to its place; the headline lines slide up from behind masks; the white card floats up and settles into its tilt; the cards inside land one by one. Respect prefers-reduced-motion.

DO NOT
- Purple or blue gradients, gradient text, glowing orbs on black
- Emoji, sparkle icons, a "New" pill
- Inter, Space Grotesk or Instrument Serif
- Three identical icon cards, invented stats, fake testimonials
- Em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 5. Retro futurism

```
You are an award-level web designer. Build my homepage in a 1970s retro-futurist style: a NASA mission brochure designed by Braun.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Cream paper #F1E3C6 with a light grain texture.
- Warm 70s palette: burnt orange #D9541E, mustard #E4A72E, deep brown #3A2214, teal #2C7A73, sand #E8C99A.
- Sunset stripe bands (mustard, orange, rust, brown) running the full width.
- Thin orbit and arc line drawings, a planet with a ring, and a small rocket, all drawn in SVG.
- Type: Michroma (wide, extended) for the headline in caps, the second line in orange; Syncopate for small headings; Space Mono for body and labels; VT323 for screen text.

LAYOUT
1. Nav: a planet logo, wide-tracked caps links, a dark brown pill button.
2. A meta row under the nav ("MISSION NO. 01 / [MY CATEGORY]" style, using real facts only).
3. Hero: the headline and a short mono paragraph on the left; on the right, my product as a CRT console: a brown rounded bezel, a dark screen with amber phosphor text listing my real features or tasks, then dials and toggle switches below.
4. The sunset stripes under the hero, a round teal badge with one real number about my product.
5. Features as "flight hardware" spec panels, then the CTA ("Countdown begins" style) and footer.

SIGNATURE MOVE
The CRT console with glowing amber text and scanlines.

PAGE-LOAD INTRO (2.5 s, then still)
A 1970s broadcast powering on: the stripes wipe in from the left one by one, the orbit lines draw themselves, the CRT goes dot, then a bright line, then a full screen, and the amber rows appear line by line with a flicker; the dials sweep to their values; the headline tracks in from very wide letter-spacing; the rocket arcs in. Respect prefers-reduced-motion.

DO NOT
- Neon, purple, gradients that aren't part of the palette, glassmorphism
- Emoji or sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, fake logos
- Em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 6. Neo-Swiss

```
You are an award-level web designer. Build my homepage in a modern Swiss / International Typographic Style.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- White #FFFFFF, black #0A0A0A, and ONE signal colour: Swiss red #E30613. Greys only for small captions (#6D6D6D).
- A strict 12-column grid that stays faintly visible as hairline columns (#E9E9E9) across the whole page.
- Type: Archivo only. A huge, tight headline (weight 800, around 200px, -0.05em, line-height 0.85), flush left, ragged right. Small 14 to 16px captions in two-line stacks.
- No rounded corners, no shadows, no cards. Structure comes from thin black rules and the grid.

LAYOUT
1. Nav: the logo on the left, links placed on grid columns, a black square button with an arrow.
2. A caption row under the nav: four small two-line captions on columns 1, 4, 7 and 10 (what it is, what it does, the version or date, the location).
3. Hero: an asymmetric composition. A huge red circle bleeding off the right edge, a black square on the grid, the giant two-line headline with red square full stops, and a short sentence with two square buttons above it.
4. A rule, then real customer wordmarks spread across the columns (only if they're real).
5. Numbered sections ("01 Features", "02 Numbers", "03 Start"): my product as a strict typographic table with numbered rows and thin progress bars, then the CTA and footer.

SIGNATURE MOVE
The red square full stops and the red circle cut off by the edge of the page.

PAGE-LOAD INTRO (2.5 s, then still)
A poster being set: the grid lines draw down the page, the rules extend from the left, each headline word rises from behind a hard mask, the square steps into place column by column, the red circle slides in from the right edge, and the red full stops pop last. Mechanical expo ease-out, no bounce, no fades. Respect prefers-reduced-motion.

DO NOT
- Rounded corners, shadows, gradients, glassmorphism
- A second accent colour, emoji, icons as decoration
- Inter, Space Grotesk or Instrument Serif
- Invented stats or fake logos
- Em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 7. Minimalism

```
You are an award-level web designer. Build my homepage in a strict minimalist style, in the spirit of Dieter Rams and Teenage Engineering.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Warm off-white #F2F0EA, near-black ink #1B1A17, warm greys (#8B877E, #B5B0A5, #DCD8CE for hairlines).
- ONE accent, used once: a small orange dot #E8501A.
- Type: Geist only, weights 400 and 500. Small sizes (15 to 17px body). The headline is moderate (around 90px, -0.04em) and its second line is greyed back to #B5B0A5.
- No shadows, gradients, cards, icons or borders except 1px hairlines.

LAYOUT
1. Nav: a tiny circle logo and the name, four grey links, "Try [name] →" as plain text.
2. Hero, on a calm grid: a small label line ("[Name]  [category], version 1"), the two-line headline, one sentence, a black pill button and a plain underlined text link.
3. The focal point: one precise, quiet product graphic on the right, like a Braun dial (a week dial with tick marks, day labels and a hand), with the single orange dot marking the one thing that matters. Three tiny captions under it.
4. A hairline, then customer wordmarks in grey (only if they're real).
5. Features as a quiet three-column list of plain text, then a one-line CTA and a one-line footer.

SIGNATURE MOVE
The single orange dot, and nothing else in colour on the whole page.

PAGE-LOAD INTRO (2.8 s, then still)
Almost nothing moves, on purpose: text lines fade up 6px one after another with a long ease, the hairlines draw from left to right, the dial's ticks appear in one clockwise sweep, the hand turns slowly to its position, and the orange dot appears last with a tiny scale. Respect prefers-reduced-motion.

DO NOT
- A second colour, shadows, gradients, cards, icons
- Emoji or sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Empty-looking sections: every space needs a clear focal point
- Invented stats, em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 8. Kinetic type

```
You are an award-level web designer. Build my homepage where typography IS the design.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Two colours only: near-black #0C0C0B and acid lime #D7FF2E.
- Type: "Anybody", a Google variable font with width and weight axes, for everything big; JetBrains Mono for small labels.
- The headline is gigantic (around 290px), filling the screen edge to edge and cropped by the edges. Alternate solid lime words with outlined words (a 2px lime stroke, transparent fill). Solid words are wide and black-weight; outlined words are condensed.

LAYOUT
1. Nav: a bold lime wordmark, tiny mono links, a solid lime button.
2. Hero: my 2 to 4 word headline split across two huge rows (a solid word and an outlined word on each row).
3. A lime ribbon tilted about 4 degrees cutting across the headline, scrolling my tagline in black caps with diamond separators. Two more full-width ribbons lower down, scrolling in opposite directions.
4. One sentence, a round rotating text badge ("START FREE / NO CARD" style, true for my product) and two buttons.
5. Features kept minimal: each one a single huge word with one small mono line, then the CTA ("[Name]. Now." style) and the footer.

SIGNATURE MOVE
The outlined words "breathe": their width axis stretches and squeezes on a slow loop.

PAGE-LOAD INTRO (2.7 s, then the loops)
A title sequence: each giant word flies in along its own axis with heavy momentum and overshoot, morphing width and weight from an extreme to its final value as it lands; the tilted ribbon whips in rotating to its angle; the nav slams down; the badge stamps in. It must still read as motion in a single screenshot. Respect prefers-reduced-motion.

DO NOT
- A third colour, gradients, glow, glassmorphism, photos
- Emoji or sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## 9. Bento

```
You are an award-level web designer. Build my homepage as an Apple-keynote bento grid.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- A light neutral background #F5F5F7, ink #1D1D1F, grey #8A8A90.
- Tiles: mostly white, 28px corners, no borders and no shadows; one black tile and one tinted tile for rhythm.
- One accent blue #0A66FF for the main button and selected states, plus green #1AA260 only where something means "good" or "fast".
- Type: Geist for everything, Geist Mono for small caps labels ("THE PLAN", "FAST"). A big tight headline (around 120px, -0.045em) with the second line in grey.

LAYOUT
1. Nav: logo, 4 links, a black pill button.
2. A short hero: the two-line headline on the left; one sentence and two buttons on the right.
3. The bento grid starts straight away, sized by what each tile holds, not as a template:
   - a large tile with my real product UI (sidebar, list rows with tags, dates, avatars),
   - a tall black tile with one huge number about my product and a small bar chart in green,
   - tiles for each feature, each with a real mini-UI (a lock, a mini week calendar flagging something late, an uptime strip),
   - a tile of customer wordmarks only if they're real, and a CTA tile.
4. A one-line footer.

SIGNATURE MOVE
The black stat tile: one enormous number with a tiny chart, the only dark element on the page.

PAGE-LOAD INTRO (2.6 s, then still)
Keynote calm: the headline lines rise from behind masks, then the tiles assemble in a diagonal wave from the top left (each scaling up from 0.92 with opacity), the chart bars grow one by one, the big number rolls up like an odometer (clip each digit), and the list rows slide in last. Respect prefers-reduced-motion.

DO NOT
- Tiles sized before you know their content, identical tile sizes
- Gradient text, glowing blobs, glassmorphism, emoji, sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## Cyberpunk section

Seven more prompts, one per cyberpunk style, in the same format. The examples for these were built for a different made-up app, Orbit, a reel planner.

### 1. Neon-noir

```
You are an award-level web designer. Build my homepage as a neon-noir club flyer: a printed rave poster, not a tech landing page.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Near-black with a violet cast #07050C, raised panels #120E1C, text #F6F3FF, muted text #B9B1D6. A fine film grain over everything.
- One loud colour: acid lime #D4FF2A. Two supports used sparingly: violet #6A22FF and magenta #FF2BD0.
- Type: Sofia Sans Extra Condensed 800 and 900 italic, uppercase, for the headline (around 16vw, line-height 0.86). Schibsted Grotesk 400 and 600 for body text.
- The whole headline block is tilted -4 degrees, like a flyer pasted up slightly crooked. The last line sits inside a solid lime slab with black type.
- Small tilted "sticker" labels in lime, violet and magenta carry the three facts about my product.

LAYOUT
1. Nav: logo, 3 links, an outlined button.
2. Hero: the tilted headline on the left, overlapping the hero object on the right. Below it the stickers and one lime button. A lime ticket stub in the corner shows one real detail from my product (a day and a time, for example).
3. A week or list section shown as a row of gig-poster tickets, one per item, each with a real title.
4. Three steps in order, numbered in huge outlined condensed numerals.
5. One proof band: a single real number set enormous in lime, with one sentence of context.
6. A sign-up band, then a small footer.

SIGNATURE MOVE
A chrome ring (a thick torus) drawn in CSS or SVG with conic gradients, reflecting lime, violet and magenta. It sits behind the headline and the headline overlaps it.

PAGE-LOAD INTRO (2.6 s, then still)
Black screen. The headline lines slap in one after another with a small overshoot, like posters being pasted up. The lime slab wipes in behind the last line. The chrome ring rotates a quarter turn into place. The stickers stamp down last (scale from 1.3 to 1 with a 2 degree settle). Respect prefers-reduced-motion.

DO NOT
- Soft neon glows on everything, glowing blobs, purple-to-blue gradient text
- Glass cards, a "New" pill, emoji, sparkle icons, three identical icon cards
- A straight, centred headline: the tilt is the point
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 2. HUD

```
You are an award-level web designer. Build my homepage as a planetarium HUD: a calm observatory instrument, not a sci-fi game menu.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Deep indigo space #07061A, panels #0B0A24, hairlines #211E48 and #37336F. Text #F4F3FF, muted #B0ADD8.
- One accent only: periwinkle #9D9AFF (lighter #C3C1FF for hover). No second colour.
- Type: Lexend Giga 200 and 300, uppercase, very wide (0.08em tracking) for the headline, set small and quiet (around 44px). Lexend 300 for body. JetBrains Mono 400 at 10 to 11px, uppercase, 0.14em tracking, for every label.
- Lines are 1px. Nothing glows. Everything looks measured.

LAYOUT
1. Nav: a small logo, 2 links, an outlined button, all in mono caps.
2. Hero, full screen: on the left a mono label, the headline, one sentence and one periwinkle pill button. On the right a large moon.
3. Around the moon: thin elliptical orbit rings with small markers on them, one per item of my product (seven days, for example). Each marker has a leader line to a mono label with a real value.
4. Below: one section that puts the same items on a single dial, with a list beside it. Selecting an item rotates the dial to it.
5. A one-line footer.

SIGNATURE MOVE
The moon: a cratered sphere drawn on canvas or in SVG (procedural craters, a soft terminator shadow, lit from the upper left), in periwinkle greys. It is the only large object on the page.

PAGE-LOAD INTRO (3 s, then still)
Stars fade up. The moon rises in from the right, slightly blurred, and sharpens. The orbit rings draw themselves on (stroke-dashoffset), then the markers travel along them to their places and the leader lines extend to their labels one by one. The headline fades up last, letter-spacing easing from wide to its final value. Respect prefers-reduced-motion.

DO NOT
- Cyan and orange "game HUD" colours, glowing lines, scan lines, corner brackets on every box
- Fake data readouts and random numbers that mean nothing: every label is a real value from my product
- Gradient text, glass cards, emoji, sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 3. Glitch

```
You are an award-level web designer. Build my homepage as a paused VHS tape of a late-night edit session: glitch as a material, not as a filter on everything.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Tape black #05060D, panels #0A0C18, lines #262A40. Text warm white #F1ECDF, dim #A4A9BD.
- Main accent: acid yellow #E6FF1F. Glitch colours used only inside the effects: magenta #FF2BD1 and cyan #19F0FF for the colour split, red #FF2A3C for the REC light.
- Type: Chakra Petch 500 and 700, uppercase, for the headline. Knewave for one neon-handwritten phrase in acid yellow, tilted up 6 degrees with a soft bloom. JetBrains Mono for timecodes and labels.
- The hero background is a dark video frame drawn on canvas: blurred vertical streaks of colour like a street at night, scan lines, tape noise, and a few horizontal bands that slip sideways.

LAYOUT
1. Nav: logo, 3 links, an outlined button. Under it a thin deck strip: REC light, tape counter, a running timecode.
2. Hero: a small status tag ("MASTERING"), a two-line headline in Chakra Petch, then the key phrase in neon handwriting. One sentence, an acid-yellow button and an outlined one.
3. A row of seven small tape thumbnails (9:16), one per item, with a mono label and time. Clicking one "plays" it in the hero.
4. Three steps as three tape labels.
5. One proof band with one real number, then a sign-up band and footer.

SIGNATURE MOVE
A tracking error: every few seconds, one horizontal band of the hero slips a few pixels sideways and splits into magenta and cyan for 120 ms, then snaps back. The text stays readable throughout.

PAGE-LOAD INTRO (2.8 s, then still)
Blue "no signal" screen for a beat, then the picture rolls in vertically like a deck finding tracking. The headline arrives with two short colour-split jitters and locks. The handwriting writes itself on left to right (a clip-path wipe) and its glow switches on like a tube. The timecode starts counting. Respect prefers-reduced-motion: no flicker, no slipping bands.

DO NOT
- Glitch on body text, flicker faster than 3 times a second, anything that hurts legibility
- Matrix green code rain, "hacker" terminal clichés, glowing blobs
- Gradient text, glass cards, emoji, sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 4. Synthwave

```
You are an award-level web designer. Build my homepage as the sleeve of a synthwave record label release: a printed cassette inlay, not a sunset grid.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Midnight indigo #0B0627, panels #110939, rules #2C2070. Text cream #F4EAD2, dim #B8AFD9.
- Two inks: hot pink #FF2E93 and electric blue #2B5CFF, with a lighter sky blue #57B8FF. A printed paper colour #EFE5CC for the cassette label.
- Type: Big Shoulders Display 800 and 900, uppercase, tall and tight, for the headline (the last line in pink). IBM Plex Mono for small text. Permanent Marker for anything "handwritten" on the cassette label.
- Print noise over the dark areas. Rules and catalogue numbers like a real sleeve ("SIDE A", "No 7", a run time).

LAYOUT
1. Nav: logo, 3 links, an outlined button.
2. A full-width marquee line of huge outlined type (stroke only, no fill) that scrolls slowly, with small blue stars between phrases.
3. Hero: the headline on the left with one sentence and a pink button. On the right a big catalogue number in a pink-to-blue vertical blend, and the cassette overlapping it.
4. "Side A": my items as a track listing (number, title, time), one row per item.
5. Three steps as three tracks, then one proof band with one real number.
6. Sign-up band and a footer set like sleeve credits.

SIGNATURE MOVE
The cassette, drawn in SVG: a translucent shell, two reels with visible tape, screws, and a paper label where my headline is written by hand in marker. The reels turn slowly while the page is open and faster when you hover the main button.

PAGE-LOAD INTRO (2.6 s, then still)
The marquee slides in from the right. The catalogue number drops down from behind a mask. The cassette slides in and settles with a small rotation, and the reels spin up. The headline lines rise one by one, and the handwritten label is written on last. Respect prefers-reduced-motion.

DO NOT
- The sunset with stripes, a perspective grid floor, palm trees, a chrome 80s logo
- Glow on every element, purple-to-blue gradient text, glowing blobs
- Glass cards, emoji, sparkle icons, three identical icon cards
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 5. Cyber-brutalist

```
You are an award-level web designer. Build my homepage in a cyber-brutalist style: a technical drawing sheet with type built like machinery. Light, not dark.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Drafting paper #F3F2ED, white #FFFFFF for faces, ink #0C0C0C, grey text #57564F, hairlines at 13% ink.
- One signal colour: orange-red #FF3D00, used for the main button, one full stop and the active state. Nothing else is coloured.
- Type: Archivo 800 and 900 for headlines, tight (-0.04em). IBM Plex Mono 400 to 600 at 10 to 12px, uppercase, for every label, figure number and dimension.
- A visible drafting grid behind everything, with crop marks, figure numbers ("FIG. 1"), and dimension lines with arrowheads. Square corners. 1px and 2px black rules. No shadows except the hard extrusions.

LAYOUT
1. Nav: logo, 3 links with slashes, a black-outlined button. One rule under it.
2. Hero, top half: the three key numbers of my product (for example 7, 60, 10) as huge extruded 3D numerals on the grid, each with a dimension line and a mono caption saying what it measures.
3. Hero, bottom half: an index counter ("1/5") in outlined type, the headline in Archivo 900 ending in an orange full stop, one sentence and the orange button.
4. My items as an index table: number, title, time, in mono, with ruled rows.
5. Three steps with a small stepper, then one proof section with one real number.
6. Sign-up section and a ruled footer.

SIGNATURE MOVE
The extruded numerals: white faces with a black outline, and a deep oblique extrusion filled with diagonal hatching, drawn in SVG so they look machined. They sit on a tilted baseline.

PAGE-LOAD INTRO (2.4 s, then still)
The grid lines draw across the sheet. Each numeral rises out of the page as its extrusion grows from 0 to full depth, one after another. The dimension lines extend and their captions type on. The headline wipes in from behind a mask and the orange full stop lands last. Respect prefers-reduced-motion.

DO NOT
- Dark mode, neon, glows, gradients of any kind
- Rounded corners, soft shadows, glass cards, emoji, sparkle icons
- Decoration with no meaning: every label and dimension describes something real
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 6. Biopunk

```
You are an award-level web designer. Build my homepage in a biopunk style: a lab notebook where something is growing. Editorial and quiet, not slimy.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Near-black with a green cast #080A08, lines #23271F and #3B4035. Text bone #ECE8DC, secondary #A8A599.
- One living colour: lab green #B8FF2E (lighter #D0FF73). Amber #FFB454 only for a warning or a late item.
- Type: Instrument Serif for the headline, large (around 96px), sentence case, with the key word in green italic. JetBrains Mono 400 at 10 to 11px, uppercase, wide tracking, for every label and reading.
- Generous empty space. Hairlines only. The page should feel like a specimen sheet.

LAYOUT
1. Nav: a small serif logo, 3 mono links, an outlined button.
2. Hero: a mono label, the serif headline and one sentence on the left, with a small green button. On the right the petri dish, large, with thin leader lines to mono callouts that state real things about my product.
3. A small specimen table under the headline: three rows of label and value.
4. My items as a row of seven small dishes or slides, one per item, each at a different stage of growth.
5. Three steps written as a short lab protocol, then one proof section with one real number.
6. Sign-up section and a footer.

SIGNATURE MOVE
The culture: inside a round glass dish with a fine tick-marked rim, a reaction-diffusion pattern (Gray-Scott, drawn on canvas) grows outward from a few seed points into a living maze of green lines. It grows once, then holds almost still, breathing slightly.

PAGE-LOAD INTRO (3.2 s, then still)
The dish rim draws on as a circle. A few green dots appear and the pattern grows out from them until it fills the dish. While it grows, the headline lines fade up and the callout lines extend to their labels. The table values count up last. Respect prefers-reduced-motion: show the grown dish as a still image.

DO NOT
- Slime, drips, tentacles, toxic-waste green on everything, horror imagery
- Glowing blobs, gradient text, glass cards, emoji, sparkle icons
- Fake readings: every label on the dish is a real fact about my product
- Inter or Space Grotesk
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

### 7. Neo-Tokyo

```
You are an award-level web designer. Build my homepage in a Neo-Tokyo style: a railway departure board in a station at night. Transit signage, not neon signs and anime.

MY SITE
- Name: [brand name]
- What it does, in one line: [what it does]
- Who it's for: [ideal customer]
- Main action: [e.g. Start free / Book a call]

THE LOOK
- Station black #0A0A0B, board coal #131314, steel #2B2C2F. Text warm white #F4F1E8, muted #A5A299.
- One line colour, like a metro line: orange #FF6B1A. It marks the platform number, the active row and the main action. Nothing else is coloured.
- Type: Archivo (variable width) for everything, 400 to 800, with the board letters set wide and evenly spaced in fixed cells. Zen Kaku Gothic New 700 for one or two small Japanese characters used as real signage (a weekday, for example), never as decoration.
- Background: a dark tiled or brick station wall with a soft pool of light on the floor, drawn in CSS.

LAYOUT
1. Nav: a round logo mark, 3 links, a white outlined pill button.
2. Hero: on the left a platform sign (an orange square with a large number, then the next item, its time and an arrow), one sentence and a white pill button. On the right the departure board.
3. The board: my headline spelled out in split-flap letters across three rows, then a timetable under it with one row per item (day, title, time, platform, status).
4. A section for the full week or list on light paper #EFECE3, set like a printed timetable.
5. Three steps, then one proof section with one real number.
6. Sign-up section and a footer.

SIGNATURE MOVE
The split-flap board: every character is its own flap cell with a hairline split through the middle, a slightly lighter top half and a real flip animation (the top half folds down over the bottom). Selecting a row flips the headline to that item.

PAGE-LOAD INTRO (3 s, then still)
The board starts blank. Every cell flips through random letters and settles left to right, row by row, until the headline is spelled out. The timetable rows clack in after it, the active row turns orange, and the platform sign slides in last. Respect prefers-reduced-motion: show the settled board.

DO NOT
- Neon kanji signs, cherry blossom, rain-soaked alley photos, anime references
- Random Japanese text as decoration, pink and cyan neon, glowing blobs
- Gradient text, glass cards, emoji, sparkle icons
- Inter, Space Grotesk or Instrument Serif
- Invented stats, fake testimonials, em dashes or buzzwords ("seamless", "supercharge", "unlock")

GOLD STANDARD: AWWWARDS SITE OF THE DAY
Build this to be judged the way an Awwwards jury judges: Design 40%, Usability 30%, Creativity 20%, Content 10%, each scored 1 to 10. Solid professional work scores 7 and nobody remembers it. The target is 9 overall (Site of the Day level) with no category under 8.5.

1. System first. Before any layout, write the design tokens as CSS variables: colours, a type scale on one ratio, spacing on a 4px/8px scale, radii, and motion durations and easings. Use only those. Any value off the system is a bug.
2. Design (40%). Every value is chosen on purpose. Align optically, not just mathematically. Tighten tracking on large type, use tabular numerals for figures, text-wrap: balance on headings, no widows or orphans. Keep it consistent everywhere: the odd one out reads as a mistake.
3. Usability (30%). Recompose the layout (don't just shrink it) at 360, 390, 768, 1024, 1440 and 1920px. Touch targets at least 44px, visible focus states, WCAG AA contrast, semantic HTML with alt text and labels, no layout shift. Animate only transform and opacity so it holds 60fps, give every hover a touch equivalent, and ship a calm prefers-reduced-motion version. No heavy libraries.
4. Creativity (20%). Name the obvious version of this page, then go past it. Give it one memorable moment a juror would screenshot.
5. Content (10%). Say less. No subtitle that repeats the headline, no text describing what a visual already shows. Specific, plain sentences in my voice. Never invent numbers, customers or testimonials: leave a [placeholder] wherever I haven't given you a real one.
6. Motion. Every animation has a job, a tuned curve (never the default "ease"), and a named animation principle (anticipation, follow-through, slow in and out, arcs). Nothing loops unless it means something.
7. Zero mistakes. No console errors, no leftover placeholder text except my brackets, a real <title> and meta description, an inline SVG favicon and social preview tags.

OUTPUT
One self-contained index.html: inline CSS and JS, Google Fonts allowed, no external images (draw everything in CSS or SVG).

BEFORE YOU HAND IT OVER
Judge it as a harsh Awwwards juror who has seen this year's winners. Score Design, Usability, Creativity and Content 1 to 10 with one line of evidence each, then the weighted total. List every problem, biggest first, as "what I see → why it hurts → the fix". Fix them and score again. Only hand over the file when it reaches 9 with nothing under 8.5, then show me the final scores and the moment you think would make a juror say "wow".
```

---

## How to send these through ManyChat

Instagram DMs max out at 1,000 characters, and these run 4,500 to 4,850. Two ways round it:

1. **A link (recommended).** Put all nine on one page with a "Copy prompt" button each, and the DM says: "Here's your [aesthetic] prompt 👇" with a button that opens that prompt. People copy one clean block instead of three broken messages.
2. **Five messages in a row.** In the ManyChat flow, add five text blocks back to back (part 1/5 to 5/5), each under 1,000 characters. It works, but it's very clunky to copy on a phone, so the link is the better option.

The short versions in MANYCHAT-PROMPTS.md still work as single DMs if you'd rather keep it simple.
