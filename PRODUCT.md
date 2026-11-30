# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Primary: parents and guardians booking a child.** They arrive (often from Instagram/TikTok or a friend's share, usually on a phone), look for a masterclass their child will enjoy, check that it is free and when/where it runs, and sign up via the form or by phone. Children do not use the site themselves.
- **Secondary: prospective sponsors.** New sponsors visit to understand what the studio is and does, and judge whether it is a real, trustworthy project worth supporting.

The studio serves any child: classes are inclusive and open to every family, held at a rehabilitation centre, with tasks adapted to each child's abilities.

## Product Purpose

Paprika Artstudio («Паприка») is an inclusive creative studio running free masterclasses for children: cooking, crafts, painting, decor and gifts, and nature (17–18 classes across 5 directions). The site exists to turn interested families into sign-ups.

**Success right now = more sign-ups** (form submissions and calls). Sponsor credibility is a supporting outcome: the same honest presentation of the studio serves both.

## Positioning

Free, inclusive, hands-on classes in a warm setting inside a rehabilitation centre, where every child works at their own pace and makes things with their own hands («Безкоштовно · Інклюзивно · Власноруч · Тепло»). Led by named masters with personal stories, not an anonymous course catalogue.

## Operating Context

- Location and schedule: Підгородне, вул. Шосейна, 90Б; Tue/Wed/Thu 16:00–18:00. Registration is mandatory; the studio calls back to confirm.
- Contact: +380 67 171 72 88, +380 93 885 00 40; Instagram and TikTok `@paprika_artstudio`.
- The studio also runs corporate masterclasses for adults (mentioned on the site; not a primary audience).
- Content is maintained by non-developers: class texts in `data/masterclasses.json`, photos in `images/masterclasses/<slug>/`, then `node tools/build-masterclasses.js` regenerates the catalogue, detail pages and the homepage classes block. Generated pages are never edited by hand.

## Capabilities and Constraints

- Static site: `index.html`, `masterclasses.html`, `masterclasses/<slug>.html`, `css/style.css` (BEM, variables in `:root`), `js/main.js`, Node generator in `tools/`. Must work without JavaScript (filters hidden, all cards shown).
- Language: Ukrainian (`lang="uk"`).
- Features: catalogue with direction filters (state kept in URL), detail pages with gallery/lightbox, click-to-load YouTube (nocookie) or Instagram links, share button (`navigator.share` with copy fallback), booking form with validation, mobile sticky call + sign-up bar.
- Masters: Світлана Марченко (head, pastry chef), Вікторія Шостак (straw weaving), Олена Фоменко (creative techniques). `master: null` hides the master card where attribution is unconfirmed.
- **Undecided:** the booking form does not send anywhere yet (simulated in `js/main.js`; backend service not chosen). Site URL unknown (`SITE_URL` empty, so no canonical/og:url/sitemap). Videos not yet uploaded; placeholders shown. Most photos are only 320px wide; larger originals wanted.

## Brand Commitments

- Name: Paprika Artstudio / студія «Паприка»; existing logo `images/logo.png`.
- Voice: warm, simple, encouraging Ukrainian; about children's small victories and pride in their own work («Де народжуються усмішки та маленькі перемоги», «Разом робимо світ яскравішим!»).
- Free classes is a core promise; always visible.

## Evidence on Hand

- Real class photos in `images/masterclasses/<slug>/` (some classes have none yet), master portraits, about/gallery photos in `images/`.
- Masters' personal stories and quotes on the homepage and in `data/masterclasses.json`.
- Raw videos and «Мамин день» photos in `_materials/` (not published).
- No testimonials, sponsor logos, attendance numbers or press exist. Do not invent them.

## Product Principles

1. Booking is the goal: every page leads a parent to sign up or call, with "free" and "registration required" stated plainly.
2. Real children's work and real masters are the proof; never stock imagery or invented claims.
3. Inclusive by default: plain language, calm pace, nothing that makes a family feel their child doesn't fit.
4. Honest enough for a sponsor: show what the studio actually does, who runs it, and where.
5. Editable by the studio: content changes go through the JSON + generator, never hand-edited pages.

## Accessibility & Inclusion

- Inclusive audience: plain, friendly Ukrainian; no jargon.
- WCAG AA contrast (button `#cd4b16` with white text chosen for ≥4.5:1); focus ring `3px solid #f6b93b`; touch targets ≥44px; real `<a>`/`<button>` elements.
- All animation disabled under `prefers-reduced-motion: reduce`; meaningful `alt` text on photos.
