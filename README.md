# Wage Justice Help — Denver Airport TSA Screening

Static GitHub Pages rebuild of https://wagejusticehelp.com/,
converted from the client's supplied file (`index-3dafe05c.html`,
"DEN TSA Page, Friendly") into our current framework format.
Built from the overtime Version A build
(`github-overtime-justice-help-landing-page/`), same firm, same
embed, recolored and re-laid-out for this version. HTML + CSS
only, no PHP.

## Update — 2026-12-04: hero image + live files carried over

- **Base files:** this folder now holds his current live page
  (`index-cb0fdb0b.html` / `style-11e9cd0f.css`, uploaded
  2026-12-04), replacing the Nov 20 delivery + Dec 1 patch.
  His live edits carried over: new H1 ("Were You Paid for Your
  Time in the TSA Line?"), the "Free, confidential review. No
  fee unless we win." hero note (badges removed), the breaks
  aside moved inside the form card, IBM Plex Sans headings,
  favicon + og:image, and the form embed below.
- **Hero image:** the text-free Denver food-worker photo fills
  the empty space in the hero's left column, below the headline
  and text, beside the form card (desktop); on mobile it drops
  below the form so the form stays near the top. Uses the wide
  16:9 crop `images/denver-food-worker-wide.webp`. The form
  card itself is untouched — the Dec 1–4 flex fix (no fixed
  height, iframe height driven by the embed) is in these files
  as verified live 2026-12-04.
- **Stylesheet is `css/style.css?v=3`** (fresh cache-buster;
  the live page currently links it with no version).
- **Form embed is now nf_77bb20c03b224412814ef475b80072fc
  (formId 22)** — the live form was swapped after the Nov 20
  delivery (which had nf_3270a8... / formId 18), same as the
  checklist page's form swap. Carried over as uploaded.
- **Hero height:** the image makes the hero roughly 60px taller
  on the first question, so the form card's overlap with the
  next section is reduced on Q1; it grows back on longer steps
  (step 2 and contact run taller than the hero). Nothing
  overlaps the journey heading. Not measured live yet — re-check
  after deploy.

## Update — 2026-12-04: FAQ converted to the Denver claim

- **Base files:** his 16:19 upload (`index-65b519b8.html` /
  `style-92967c42.css`), built on the 15:26 hero-image delivery
  (hero figure, `?v=3`, formId 22 all carried over). His two
  other edits kept: "Call Us At:" before the header phone, and
  a `<br>` before the journey section's button.
- **FAQ converted:** the placeholder was the data-center
  overtime page's FAQ (7 questions, `id="coverage"`, closing
  button "CHECK MY OVERTIME PAY"). It is now the Denver wage
  FAQ (`id="faq"`), 7 white cards in the page's own style:
  the two one-word "No" answers were written out from the
  page's own copy (employer retaliation — the form's own
  "illegal to punish you" line; pay stubs — the form asks for
  no documents); "What kind of workers" now reads Denver
  Airport restaurant and shop workers, current or former, and
  the pay types the form actually asks; the overtime-rate /
  bonus / per diem question was replaced — it has no Denver
  equivalent — with "What unpaid time might count?" (TSA line,
  screening, train or walk, plus missed breaks, with the
  journey card's Colorado-law line); the lawsuit-enrollment
  and who-reviews answers are unchanged (they already match
  this page's disclaimer); "What happens after I submit" now
  follows this page's three steps. Closing button is now
  "REQUEST A CASE REVIEW", the page's own CTA text.
- **Stylesheet is `css/style.css?v=4`** (new cache-buster for
  the FAQ rules).

## Subject

Denver International Airport restaurant and shop workers —
current or former — who must clear TSA security before they can
clock in. The claim is unpaid pre-shift time (TSA line,
screening, train or walk to the post) and, secondarily, missed
rest breaks and worked-through meal breaks. Colorado law only;
no other state, trade, or employer is named. This is a
different claim from the data-center overtime pages — no data
centers, no overtime premium.

## Framework carried over (unchanged)

- MTAA CIPA block script in the head
- Meta Pixel **1238664640565416** + ViewContent
- MTAA form embed **nf_77bb20c03b224412814ef475b80072fc** (formId 22)
  in the overflow form card (hangs past the hero; the card flexes
  with the form)
- Relative footer legal links (privacy-policy.html / disclaimer.html)

## Branding

- **Kennedy Law Firm, LLP**, 2925 Richmond Ave., Ste. 1200,
  Houston, TX 77098 — Galvin Kennedy responsible for the page
- Phone **713-425-6445** in the header and footer (the rendered
  sample displays it twice)
- Header carries the gold KENNEDY logo image, as on the sample
- Footer disclaimer is the sample's own four paragraphs, verbatim
  (including the "not affiliated with Denver International
  Airport, the TSA, or any employer" line)
- Verified: zero traces of the overtime build or the tobacco
  framework

## Palette — sampled live from the rendered page, 2026-11-20

Matches the client's file exactly:

| Surface | Color |
|---|---|
| Page / hero / footer background | sky blue `#eaf4ff` |
| Header / cards | white `#ffffff` |
| Headings / ink | navy `#1d2a44` |
| CTA buttons | sunny yellow `#ffd15c`, navy text (hover `#ffc93a`) |
| Eyebrow / kicker / title accents | teal `#0b666b` |
| Header / footer phone | teal `#0b666b` |
| Mint callout | `#e3f6ef` |
| Form rows (sample's native form) | pale blue `#dcecff` |
| Headline highlighter | yellow `#ffd15c`–`#ffe7a8` gradient |
| Step circles | yellow `#ffd15c` |

Headings use **IBM Plex Sans** (his live edit — the Nov 20
build used Fredoka); body is **Nunito**. Buttons are full pills with the 4px
sun-deep (`#e9b322`) bottom edge, as on the sample. Section
headings carry no band on this sample, so the framework's band
was removed.

## Content — kept to what this version actually has

In the sample's order:

1. Hero: "Denver Airport Restaurant & Shop Workers: Were You
   Paid for Your Time in the TSA Line?" with the yellow
   highlight, the subhead, the "Free, confidential review. No
   fee unless we win." note, the food-worker photo below the
   copy, and the form card beside it (the breaks aside —
   "Missed rest breaks or worked through lunch? There is a
   spot for that on the form too." — sits inside the form card)
2. "Your shift starts in the security line" — the journey card
   with the four-stop path (TSA line / Screening / Train or
   walk — each "unpaid?" — then Clock in, "paid") and the mint
   "Colorado law might treat security screening as paid time."
   callout
3. "What happens next" — the same three steps as white cards
   with yellow number circles
4. "Frequently Asked Questions" — seven Q&As as white cards
   (employer retaliation, pay stubs, who it covers, what
   unpaid time counts, lawsuit enrollment, what happens after
   submitting, who reviews), closing with a "REQUEST A CASE
   REVIEW" button

No qualify cards, no closing CTA section — this version has
none, so neither does this build.

The five-question form (worked at a DEN restaurant or shop?;
when started; how paid; unpaid time before clock-in — TSA line,
screening, walk, train; break problems — rest breaks, meal
breaks, pay deducted) plus contact, employer, and consent is the
sample's native form, replaced here by our MTAA embed, as on the
overtime builds.

## CSS changes vs the overtime Version A build

Colors and heading/body font-family values only, plus the
sample's components the framework has no rule for (grouped in
the marked block at the end of style.css): the hero fee line,
the journey card with its four-stop path, the breaks aside, and
the step cards with titles. Two deliberate departures from a
pure color swap, both driven by the sample: the section-title
band is removed (this sample's headings carry none), and the
eyebrow/kicker/title-accent text uses the sample's teal instead
of the yellow action color, which is unreadable as text. The
hero renders flat sky blue — the sample has no hero photo, so
the parallax class is off the hero and its rule points at the
usual placeholder. Diff-verified.

## Placeholders — one file to drop in

- **`KENNEDY-logo.webp`** — the gold logo image, referenced in
  the header and footer (same file as the overtime builds).
  Drop it into this folder's root.

The hero photo is filled (2026-12-04): the wide 16:9 crop
`images/denver-food-worker-wide.webp` sits in the hero's left
column below the copy on desktop and below the form on mobile.
The 4:5 portrait `images/denver-food-worker.webp` is kept in
`images/` as an alternate. The other parallax bands point at
`YOUR-IMAGE-URL-HERE` (unused on this page's sections, kept
from the framework).

## Flags

- **The fee line comes from the live page, not the file.**
  The rendered hero carries "If you're a fit, we'll pay to look
  into your case — no fee unless you win." — the supplied file
  has no fee language anywhere. It is included in the hero as
  rendered live. This is the first Kennedy page with fee
  language; the overtime pages had none.
- **The sample's own form has an empty lead endpoint**, same as
  both overtime versions (`leadEndpoint: ""`). This build uses
  our MTAA embed instead, so leads flow normally.
- **The sample has no legal links at all** — no Privacy Policy,
  Disclaimer, or Terms links anywhere on the page. The
  framework's relative privacy-policy.html / disclaimer.html
  links are kept (his own pages). (The file also flags its own
  privacy URL as "not set.")
- **Pixel:** the client's file carries its own pixel
  (249210042119489). This build keeps our framework pixel; swap
  the two `fbq('init', ...)` / noscript lines if this campaign
  runs on the client's pixel instead.
- **Form questions verified from the file only.** The live page
  shows only Question 1 until it is answered (per the no-submit
  inspection rule); questions 2–5, contact fields, and consent
  text are taken from the supplied file, and Q1 matches it
  exactly.
- **Hero image (2026-12-04).** Desktop: the wide 16:9 crop
  fills the left column below the copy, beside the form card
  (the form spans both grid rows). Mobile: the figure sits
  after the form in the document, so it drops below the form
  and the form stays near the top. The hero runs roughly 60px
  taller on Q1; the card's overlap with the next section is
  reduced on the first question and grows back on longer steps.
  Rendered heights not measured live yet — re-check after
  deploy.
- **Live form swap (2026-12-04).** The live form embed is now
  nf_77bb20c03b224412814ef475b80072fc (formId 22), not the
  nf_3270a8... (formId 18) from the Nov 20 delivery. Carried
  over as uploaded; the checklist page's live form was swapped
  the same way (nf_24b83b6d... / formId 21).

## Kennedy client edits — Dec 10, 2026

Applied to this folder (the delivered FAQ build + phone-wrap fix; the files
re-uploaded Dec 10 were the Dec 4 pre-FAQ base, so edits went here instead).
Stylesheet bumped to `css/style.css?v=6` — this deploy also carries the
mobile header-phone `nowrap` fix that was not yet live.

- Header phone label: "Call Us At:" → "Call or text:"
- Subheadline: "No fee unless we win." → "No fee unless your case is won."
- Hero photo: magenta tint removed (white-balance correction), natural color.
  Files renamed to `images/denver-food-worker-wide-natural.webp` (hero) and
  `images/denver-food-worker-natural.webp` (4:5 alternate) so caches refresh;
  tinted originals removed from the folder.
- Repeat "Request a Case Review" buttons (×3): small white pills → solid teal
  `.btn--teal` (#0b666b).
- FAQ "What kind of workers does this cover?" answer replaced with the client's
  wording (airport workers at DEN, current or former, incl. restaurant/shop/other).
- Link preview: og:image pointed at the page URL; now points at the hero photo
  (absolute URL) with og:title/description/type/width/height/alt added.
- Quiz box on phones: added a small page-side script — after the visitor taps
  into the form, a step-height change (mtaa-form:resize) scrolls the card top
  back into view if it has scrolled past. The remaining symptoms (box staying
  small after Start over, questions opening scrolled to the bottom, submit
  errors above the visible area) happen inside the cross-origin MTAA iframe
  and must be fixed in the form itself: scroll to top on each step change and
  to the first error on failed submit, and send a resize after Start over.
