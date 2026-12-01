# Wage Justice Help — Businesslike Variant (Version 2)

Static GitHub Pages rebuild of the client's supplied file
(`DEN_TSA_Page__VER_2_Businesslike.html`), converted into our
current framework format. A second variation of the Denver
Airport TSA screening page — same subject and firm as the
Friendly version, a different design. Built from the overtime
checklist build
(`github-overtime-justice-help-checklist-landing-page/`), which
already carries this version's palette and type. HTML + CSS
only, no PHP.

## Subject

Same as the Friendly version: Denver International Airport
restaurant and shop workers — current or former — who must clear
TSA security before they can clock in; unpaid pre-shift time
(TSA line, screening, train or walk to the post) and, secondarily,
missed rest breaks and worked-through meal breaks. Colorado law
only; no other state, trade, or employer is named.

## Framework carried over (unchanged)

- MTAA CIPA block script in the head
- Meta Pixel **1238664640565416** + ViewContent
- MTAA form embed **nf_3270a8a1b0e4425cb70e9f97f2fa5a3c** in the
  overflow form card (hangs past the hero, scrolls internally)
- Relative footer legal links (privacy-policy.html / disclaimer.html)

## Branding

- **Kennedy Law Firm, LLP**, 2925 Richmond Ave., Ste. 1200,
  Houston, TX 77098 — Galvin Kennedy responsible for the page
- Phone **713-425-6445** in the header and footer (the file
  displays it twice)
- Header carries the firm name as **text** — there is no logo
  image in this version, so none is referenced
- Footer disclaimer is the file's own four paragraphs, verbatim
  (including the "not affiliated with Denver International
  Airport, the Transportation Security Administration, or any
  employer" line — note the TSA is spelled out here, where the
  Friendly version abbreviates it)
- Verified: zero traces of the overtime build or the tobacco
  framework

## Palette — from the client's file

The checklist build already carried this palette, so no color
re-mapping was needed:

| Surface | Color |
|---|---|
| Page / header / footer background | white `#ffffff` |
| Hero background | sky blue `#e3eeff`, amber `#ffb703` divider |
| Headings / ink | navy `#10224a` |
| CTA buttons | royal blue `#1f5fe0` (hover `#1648b0`) |
| Section-heading bands | sky `#e3eeff` |
| Form-heading bar | pale amber `#ffe7a8` |
| Summary panel | white, `#c9dcff` border, `#ffe7a8` header |
| Time-bar segments | `#fff3cf` / `#ffe7a8` / `#ffd77a` unpaid, `#c9dcff` paid |
| Unpaid / paid labels | red `#fde2de` / `#b42318`, green `#d9f2e5` / `#0f5c3a` |
| Legal note | mint `#dff5ec`, text `#0f3d2e` |
| Headline highlighter | amber `#ffb703`–`#ffe7a8` gradient |
| Header / footer phone | royal blue `#1f5fe0` |

Headings use **Source Serif 4** (the file's heading face); body
is **IBM Plex Sans**.

## Content — kept to what this version actually has

In the file's order:

1. Hero: "Denver Airport Restaurant and Shop Workers: Unpaid
   TSA Screening?" with the amber highlight, the subhead, the
   "Five questions. About 2 minutes." line, and "The issue"
   summary panel (Who / Where / What / Possible claim) beside
   the form card
2. "The unpaid time" — the lede, the time-bar figure (TSA line
   / Screening / To your post, then the clock-in divider and
   "Your shift"), the three numbered steps with descriptions,
   the green "Colorado law might treat security screening as
   paid time." note, and the breaks line
3. "What happens next" — the same three steps, as a plain
   numbered list (wording per this file: "If your situation
   may fit, the firm may call or email you to learn more.")

No FAQ, no qualify cards, no closing CTA section — this version
has none, so neither does this build.

The five-question form (worked at a DEN restaurant or shop?;
when started; how paid; unpaid time before clock-in; break
problems) plus contact, employer, and consent is the file's
native single-page form, replaced here by our MTAA embed, as
on the other Kennedy builds. Note the form questions are the
same five as the Friendly version — only the presentation
differs (dropdowns and selects instead of the stepper).

## CSS changes vs the checklist build

Layout components only — the palette and type already matched.
The marked block at the end of style.css carries this version's
components, adapted from the client's file: the hero meta line,
"The issue" summary panel, the time bar with its unpaid/paid
labels and clock-in divider, the three-step sequence (three
columns on desktop, as in the file), the legal note, and the
secondary line. The hero renders flat sky blue — this version
has no hero photo, so the parallax class is off the hero and
its rule points at the usual placeholder. The checklist card
rules from the previous build were removed. Diff-verified; all
CSS variables used are defined in `:root`.

## Placeholders

None. This version has no logo image and no hero photo — the
firm name is text and the hero is flat sky blue. The parallax
bands point at `YOUR-IMAGE-URL-HERE` (unused on this page's
sections, kept from the framework).

## Flags

- **This version is not live anywhere I could find.** The live
  wagejusticehelp.com page still shows the Friendly version
  (checked 2026-11-30) — so this build comes from the file
  alone, with no live rendering to cross-check against.
- **No fee language.** The file says nothing about fees or
  contingency, so none is claimed on this page. Note the live
  Friendly page does carry the fee line ("If you're a fit,
  we'll pay to look into your case — no fee unless you win.")
  — it is not in this file, so it is not in this build; say the
  word if it should be added here too.
- **The file carries no tracking at all** — no Meta Pixel, no
  CIPA block. This build adds our framework pixel and CIPA as
  usual. (The other Kennedy files each carried the client's
  pixel 249210042119489; this one carries none, so there is no
  client pixel to swap to.)
- **The file's native form has an empty lead endpoint**, same
  as the other Kennedy versions (`leadEndpoint: ""`). This
  build uses our MTAA embed instead, so leads flow normally.
- **The file has no legal links** — its Privacy Policy link is
  a `#privacy-policy` placeholder the file itself flags as "not
  set". The framework's relative privacy-policy.html /
  disclaimer.html links are kept (his own pages).
- **Small wording deltas vs the Friendly version, kept as
  filed:** the summary panel says "Restaurant, bar, and shop
  workers" (Friendly says restaurant and shop); the disclaimer
  says "does not establish that any employer violated the law"
  (Friendly: "does not mean any employer broke the law") and
  spells out "the Transportation Security Administration";
  step 2 of "What happens next" says "may fit" / "call or
  email" (Friendly: "might fit" / "call, text, or email").
- **Form questions verified from the file only.** No live
  Businesslike page exists to check them against.
