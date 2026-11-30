---
name: Paprika Artstudio
description: Warm, gentle, tactile site for free inclusive children's masterclasses
colors:
  paprika-button: "#cd4b16"
  paprika-orange: "#e8591a"
  paprika-deep: "#c84610"
  paprika-glow: "#ff8a4c"
  apricot: "#f4a06e"
  peach-milk: "#fde4d6"
  peach-milk-hover: "#fbd3bd"
  sunflower: "#f6b93b"
  garden-green: "#5f8f3b"
  garden-green-deep: "#3f6526"
  sprout-wash: "#f0f7e8"
  mint-leaf: "#cfe5ba"
  cocoa-ink: "#33291f"
  cocoa-soft: "#5e4f43"
  clay-muted: "#76665a"
  flour-surface: "#fff9f3"
  linen-line: "#f6e9dc"
  paper-white: "#ffffff"
  footer-cream: "#e8dccf"
  tint-cook: "#fde4d6"
  tint-craft: "#f6e9dc"
  tint-paint: "#fdf0cf"
  tint-decor: "#fbe3ea"
  tint-nature: "#e6f1dc"
typography:
  display:
    fontFamily: "Comfortaa, Nunito, sans-serif"
    fontSize: "clamp(2rem, 5.2vw, 3.3rem)"
    fontWeight: 700
    lineHeight: 1.2
  headline:
    fontFamily: "Comfortaa, Nunito, sans-serif"
    fontSize: "clamp(1.6rem, 3.5vw, 2.3rem)"
    fontWeight: 700
    lineHeight: 1.2
  title:
    fontFamily: "Comfortaa, Nunito, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.3
  body:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "0.85rem"
    fontWeight: 700
    letterSpacing: "0.08em"
rounded:
  sm: "12px"
  md: "18px"
  card: "20px"
  lg: "24px"
  hero: "48px"
  pill: "999px"
spacing:
  gutter: "20px"
  container: "1120px"
  header: "68px"
  section: "80px"
  head-gap: "36px"
  grid-gap: "24px"
components:
  button-primary:
    backgroundColor: "{colors.paprika-button}"
    textColor: "{colors.paper-white}"
    rounded: "{rounded.pill}"
    padding: "13px 28px"
    height: "44px"
  button-ghost:
    backgroundColor: "{colors.paper-white}"
    textColor: "{colors.paprika-deep}"
    rounded: "{rounded.pill}"
    padding: "13px 28px"
  button-ghost-hover:
    backgroundColor: "{colors.flour-surface}"
  cta-booking:
    backgroundColor: "{colors.paprika-button}"
    textColor: "{colors.paper-white}"
    rounded: "{rounded.pill}"
    padding: "7px 7px 7px 26px"
    height: "58px"
  share-button:
    backgroundColor: "{colors.peach-milk}"
    textColor: "{colors.cocoa-ink}"
    rounded: "{rounded.pill}"
    padding: "7px 22px 7px 7px"
    height: "58px"
  share-button-hover:
    backgroundColor: "{colors.peach-milk-hover}"
  filter-chip:
    backgroundColor: "{colors.paper-white}"
    textColor: "{colors.cocoa-ink}"
    rounded: "{rounded.pill}"
    padding: "8px 18px"
    height: "44px"
  filter-chip-selected:
    backgroundColor: "{colors.paprika-button}"
    textColor: "{colors.paper-white}"
  tag:
    backgroundColor: "{colors.flour-surface}"
    textColor: "{colors.cocoa-ink}"
    rounded: "{rounded.pill}"
    padding: "4px 12px"
  masterclass-card:
    backgroundColor: "{colors.paper-white}"
    rounded: "{rounded.lg}"
    padding: "22px 24px 24px"
  direction-tile:
    backgroundColor: "{colors.tint-cook}"
    textColor: "{colors.cocoa-ink}"
    rounded: "{rounded.card}"
    padding: "22px"
  value-tile:
    backgroundColor: "{colors.sprout-wash}"
    rounded: "{rounded.card}"
    padding: "24px"
  input:
    backgroundColor: "{colors.paper-white}"
    textColor: "{colors.cocoa-ink}"
    rounded: "{rounded.sm}"
    padding: "12px 14px"
  form-panel:
    backgroundColor: "{colors.paper-white}"
    rounded: "{rounded.lg}"
    padding: "32px"
---

# Design System: Paprika Artstudio

## Overview

**Creative North Star: "The Warm Workshop Table"**

The site should feel like the studio's craft table on a sunny afternoon: soft pastel tiles laid out within reach, rounded edges everywhere a child's hand might touch, and the children's real work at the centre. Everything is warm, gentle and tactile. Nothing shouts, nothing is sharp, and no surface feels clinical, even though the studio sits inside a rehabilitation centre.

Density is relaxed: generous section padding, short paragraphs capped at a readable measure, big friendly headings in a rounded display face. Colour comes from food and craft materials: paprika orange for the one action that matters (sign up), sunflower yellow for focus and glow, garden green for "free / safe / done", and a set of soft per-direction washes (peach, linen, butter, rose, sprout) that sort the classes without labels shouting. The hero's tilted tile mosaic around the round logo is the signature image of the world.

Motion is touch-like: surfaces rest low and rise a few pixels when a hand comes near; the main booking button breathes with a soft pulse and catches a passing shine. All of it switches off for people who ask for reduced motion.

**Key Characteristics:**
- Rounded everything: pill buttons and chips, 20–24px cards, a 48px curve under the hero.
- One warm action colour (paprika) for booking; everything else is soft washes on white and flour.
- Rounded geometric display type (Comfortaa) over a friendly humanist body (Nunito).
- Per-direction colour washes that carry through tiles, cards, tags, filters and photo placeholders.
- Real class photos and real masters; colour placeholders say honestly "Тут буде фото з заняття".
- Soft lift on touch; calm by default; reduced motion respected everywhere.

## Colors

A warm kitchen-and-craft palette: one confident paprika orange, a sunflower accent, a garden green, and soft pastel washes on white, all set in warm cocoa ink rather than black.

### Primary
- **Paprika Button** (`paprika-button`): background of every primary button, the booking CTA, selected filter chips, and the master badge. Tuned one shade darker than the mockups so white text reaches 4.55:1.
- **Paprika Orange** (`paprika-orange`): decorative and emphasis use only: the highlighted words in the hero title, input focus borders, the quote rule on master cards, mosaic tiles. Never a background behind white text.
- **Paprika Deep** (`paprika-deep`): text-strength orange: links, eyebrows, logo wordmark, master roles, ghost button text, error text, icons in white circles.
- **Paprika Glow** (`paprika-glow`) and **Apricot** (`apricot`): lighter warm tones for mosaic tiles and filter hover borders.

### Secondary
- **Sunflower** (`sunflower`): the focus ring on every interactive element and the warm halo around a hovered button. It is the colour of "you are here".
- **Garden Green** (`garden-green`) with **Garden Green Deep** (`garden-green-deep`), **Sprout Wash** (`sprout-wash`) and **Mint Leaf** (`mint-leaf`): reassurance. The dot on hero badges, value tiles ("Безкоштовно", "Інклюзивно"…), the form success message. Green text on its wash uses the deep shade for contrast.

### Tertiary
- **Peach Milk** (`peach-milk`, hover `peach-milk-hover`): the soft secondary action surface (share button, mobile call button).
- **Direction washes**: Кулінарія `tint-cook`, Ремесла `tint-craft`, Малювання `tint-paint`, Декор і подарунки `tint-decor`, Природа `tint-nature`. Each direction also has a darker icon colour and text accent, tuned to ≥4.5:1 on its wash (cook `#c84610`/`#a63a0d`, craft `#8a5a2b`/`#7a4f24`, paint `#b07a0c`/`#85600a`, decor `#b0476a`/`#93395a`, nature `#4f7a30`/`#3f6526`).

### Neutral
- **Cocoa Ink** (`cocoa-ink`): all body text and headings, the footer background, the dark photo badge (at 80% opacity), and every shadow tint.
- **Cocoa Soft** (`cocoa-soft`): secondary text inside tiles and card footers.
- **Clay Muted** (`clay-muted`): lead paragraphs, descriptions, notes.
- **Flour Surface** (`flour-surface`): alternate section background and hero gradient start.
- **Linen Line** (`linen-line`): card borders, input borders, header divider.
- **Paper White** (`paper-white`): page and card background.
- **Footer Cream** (`footer-cream`): body text on the cocoa footer.

### Named Rules
**The One Paprika Rule.** Solid paprika with white text means "sign up" (or the selected state of a control). Do not spend it on decoration, headings or secondary actions.

**The 4.5 Floor Rule.** White on paprika is already at the limit. Never lighten the button background (not even on hover); express hover with lift, halo and shine instead.

**The Wash Follows the Direction Rule.** A class's direction colour travels with it: tile, card media fallback, tag, filter chip and placeholder all use the same wash.

## Typography

**Display Font:** Comfortaa (with Nunito, sans-serif)
**Body Font:** Nunito (with system-ui, sans-serif)

**Character:** Comfortaa's round geometric letters read like cut-out craft shapes and carry the warmth; Nunito's rounded terminals keep body text friendly while staying easy to read for every parent. Both load from Google Fonts (Comfortaa 600/700, Nunito 400/600/700) and support Cyrillic.

### Hierarchy
- **Display** (700, clamp(2rem, 5.2vw, 3.3rem), 1.2): page h1 only. The hero highlights its final phrase in paprika orange.
- **Headline** (700, clamp(1.6rem, 3.5vw, 2.3rem), 1.2): section titles.
- **Title** (700, 1.2–1.4rem, 1.3): card titles, master names, subheads; values, directions and quotes also use the display face at body size.
- **Body** (400, 17px, 1.65): running text, max 64ch. Leads go to 1.1–1.15rem in Clay Muted; card text drops to 0.9rem/1.5.
- **Label** (700, 0.85rem, 0.08em, uppercase): section eyebrows in Paprika Deep ("ЗНАЙОМСТВО", "КОМАНДА"). Badges, tags and counts are 0.8–0.9rem bold without uppercase.

### Named Rules
**The Round Voice Rule.** Headings, titles, quotes and the logo wordmark are always Comfortaa; everything you read in sentences is Nunito. Headings use `text-wrap: balance`.

## Layout

Single centred container (1120px max, 20px gutters) under a sticky 68px header with a frosted white background that gains a linen border and small shadow on scroll. Sections breathe with 80px vertical padding and alternate white with Flour Surface; section heads sit 36px above their content, led by an uppercase eyebrow.

Grids are fluid rather than column-counted: masterclass cards `auto-fill, minmax(280px, 1fr)` with 24px gaps; direction tiles `minmax(190px, 1fr)` and value tiles `minmax(220px, 1fr)` with 16–18px gaps; master cards flex at 300–460px. The hero is a 1.1fr / 0.9fr split (text left, mosaic right) with a 48px bottom curve.

Breakpoints step down at 900px, 760px, 600px and 420px. On phones the menu collapses to a burger, detail-page photos become a swipeable scroll-snap strip with dot indicators, and a fixed bottom bar always shows a round peach call button plus the full booking CTA. Respect `env(safe-area-inset-*)`.

## Elevation & Depth

Soft lift on touch. Surfaces rest low on a whisper of warm cocoa-tinted shadow and rise 3–8px when hovered; nothing is ever cold grey or hard-edged. Tonal layering (white cards on flour sections, pastel washes) does most of the separation; shadows only confirm it.

### Shadow Vocabulary
- **Resting** (`0 2px 8px rgba(51,41,31,.06)`): cards, master cards, scrolled header.
- **Lifted** (`0 10px 30px rgba(51,41,31,.08)`): hovered cards and tiles, the booking form panel.
- **Accent** (`0 10px 28px rgba(232,89,26,.22)`): the logo disc in the mosaic, master badges.
- **Button** (`0 10px 24px rgba(200,70,16,.28)`): the booking CTA at rest.
- **Button hover** (`0 14px 30px rgba(232,89,26,.3), 0 0 0 5px rgba(246,185,59,.22)`): warm shadow plus a sunflower halo.

### Named Rules
**The Soft Lift Rule.** Hover means rising: buttons lift 3px, cards and tiles 4px, master cards 8px, with photos inside zooming gently (1.04–1.06). Pressing returns to rest. Shadows are always tinted with cocoa or paprika, never neutral black.

## Shapes

A fully rounded world. Buttons, chips, badges, tags and nav links are pills (999px). Cards and the form panel use 24px corners, tiles 20px, inputs and small icon squares 12px, success messages 14px. Icon holders are white circles (44px) or rounded squares. The hero ends in a 48px curve at its bottom corners. The hero mosaic tilts its grid −3° and counter-rotates the round logo disc +3°, so it looks hand-placed. Borders, where used, are 1–2px Linen Line; there are no sharp corners anywhere.

## Components

### Buttons
Tactile, confident pills, always at least 44px tall.
- **Primary:** Paprika Button fill with a 2px matching border, white bold Nunito 1rem, 13×28px padding. Hover lifts 3px and adds the Button-hover halo; a trailing arrow icon nudges 4px right.
- **Ghost:** white fill, paprika border and Paprika Deep text; hover fills with Flour Surface, no shadow.
- **Small:** 9×20px, 0.95rem.
- **Disabled/sending:** 70% opacity, progress cursor, no lift.

### Booking CTA (signature)
The main "Записатися на цей майстер-клас" button: a 58px paprika pill with a 44px white circle on the right holding a calendar-check icon in Paprika Deep. A soft white ring pulses out of the circle every 2.6s; on hover the pill lifts, gains the sunflower halo, a diagonal light shine sweeps across it, and the icon tilts forward (−8°). On the mobile bottom bar the shine runs on its own every 4s.

### Share Button
Peach Milk pill (58px) with a white circle on the left holding a heart; hover goes to Peach Milk Hover, lifts 3px and wiggles the heart. Opens the system share sheet, otherwise copies the link and shows a toast.

### Chips (filters, tags, badges)
- **Filter chip:** 44px pill, 2px Linen Line border, direction wash fill, bold 0.95rem with a soft count; hover border Apricot; selected (`aria-pressed="true"`) fills Paprika Button with white text.
- **Tag:** small pill in the direction wash, bold 0.8rem Cocoa Ink.
- **Hero badges:** white pills with a Linen Line border, muted bold 0.9rem text and a green dot.
- **Photo badge:** Cocoa Ink at 80% with white text, sitting on photos (e.g. "Є відео").

### Cards / Containers
- **Masterclass card:** white, 1px Linen Line border, 24px corners, Resting shadow; 220px photo on top (direction wash behind it), body padded 22×24px with tag, Comfortaa title, muted text. The whole card is clickable via the title link; keyboard focus draws the sunflower ring around the whole card.
- **Direction tile:** direction wash, 20px corners, 22px padding, white rounded-square icon, Comfortaa title, soft text, a count in the direction's text accent pinned to the bottom.
- **Value tile:** Sprout Wash, 20px corners, 24px padding, white icon square in green.
- **Master card:** white, 24px corners; tall portrait with a warm bottom gradient and a paprika badge, name, paprika role, and a quote set in Comfortaa with a 3px Paprika Orange left rule.
- **Photo placeholder:** direction wash with soft tiles and the line "Тут буде фото з заняття"; video placeholder shows a muted ▶ and "Тут буде відео з заняття" and is not focusable.

### Inputs / Fields
- **Style:** white, 2px Linen Line border, 12px corners, 12×14px padding, bold label above (0.95rem).
- **Hover / Focus:** border warms to `#eed7c2` on hover and Paprika Orange on focus.
- **Error:** Paprika Deep border on a `#fff6f1` wash, with a bold 0.85rem message below.
- **Select:** custom paprika chevron.
- **Success:** Sprout Wash panel with Garden Green Deep bold text.

### Navigation
Sticky frosted-white header: logo mark plus Comfortaa wordmark in Paprika Deep on the left, pill-shaped Nunito 600 links in Cocoa Ink (hover Paprika Deep) in the centre, a primary "Записатися" button on the right. On phones a burger opens the menu. The footer is Cocoa Ink with Footer Cream text and white links.

## Do's and Don'ts

### Do:
- **Do** keep every interactive element a real `<a>` or `<button>` at least 44px tall, with the 3px Sunflower focus ring (2–3px offset).
- **Do** use the direction's wash, icon and text-accent colours together wherever a class appears.
- **Do** keep text in Cocoa Ink tones on warm white or pastel washes; check 4.5:1 for every new pair.
- **Do** use real photos of the classes and masters; fall back to the honest coloured placeholder.
- **Do** wrap every animation (pulse, shine, wiggle, lift, zoom) so it is disabled under `prefers-reduced-motion: reduce`.
- **Do** round every corner: pills for controls, 20–24px for cards.

### Don't:
- **Don't** lighten the paprika button on hover or put white text on Paprika Orange (`#e8591a`, 3.57:1).
- **Don't** use solid paprika for anything other than booking and selected states.
- **Don't** use pure black, cold greys or neutral shadows; ink and shadows stay cocoa-tinted.
- **Don't** introduce sharp corners, hard borders or dense, crowded layouts.
- **Don't** use stock photos or invented imagery of children.
