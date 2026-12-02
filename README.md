# Youthwashing

Young people in the campaign photo, on the panel and in the press release, while the decision behind it stays exactly where it was. This site gives the people who plan or review that kind of work four questions to ask (timing, mandate, resources, feedback), a self-test that places a case on a ladder from decoration to decision-making power, and a group mode that shows a workshop where its own participants disagree.

Live in Swedish at [abdimannor.github.io/youthwashing](https://abdimannor.github.io/youthwashing/) and in English at [/en/](https://abdimannor.github.io/youthwashing/en/).

![The home page: "Ungdomsinflytande måste vara mer än en bild i en kampanj." on dark green, with four rising bars for the four levels of participation](og.png)

## The argument

Youthwashing is when a company, public body or organisation uses young people's language, look or engagement to seem modern and responsive without sharing responsibility, budget or decision-making power. The site does not treat every campaign with young faces as suspect. Visibility can be worth something. The question it keeps asking is whether young people's perspective changed direction, priorities or results, or whether they were the face of a decision made elsewhere.

Its rule of thumb, from the method page: if young people are used for legitimacy, they should also get legitimate ways to influence. Otherwise the representation is mostly decoration.

It is written for teachers and student councils, youth organisations, communications and campaign staff, and municipal officials who run consultations. Young people can use it too, to judge whether an invitation to "take part" is worth their time.

## What is on the site

| Page | What it holds |
|---|---|
| `index.html` | The definition, three warning signs, the four levels (decoration, consultation, co-creation, decision-making power), the self-test, five questions to ask before a campaign launches, and three Swedish youth organisations to follow |
| `fall.html` | Four constructed cases (a school, an association, a clothing brand, a municipality), each showing symbolic and real participation side by side, with questions to ask. None describes a real organisation, and the page says so |
| `om.html` | Why the site exists and the four review questions it is built on |
| `workshop.html` | The material as projector slides |
| `arbetsblad.html` | A printable A4 worksheet |
| `gruppen.html` | Group mode: paste everyone's self-test codes and see where the group splits |
| `kontakt.html` | Three ways to use the material, and a contact form |

`en/` has all seven pages in English.

## How the self-test places a case

You answer the four review questions with yes, partly or no and tick any of the three warning signs. The placement rules are short enough to print under the result, and the page does:

- Decision-making power needs yes on both mandate and resources.
- Co-creation needs yes on timing and at least partly on mandate.
- Consultation means young people get to give views in some form: at least partly on mandate, timing or feedback.
- Each ticked warning sign moves the case one step down.

Resources alone never lift a case off the bottom step, and a single warning sign can take a case that looks like co-creation back to consultation. The page calls the result a rough guide, not a rating.

The answers live in the URL (`#test=2101-13-Name`), so a result can be bookmarked or sent as a link. "Compare with another organisation" saves the first case and puts both on the same ladder and in a table (`#jamfor=…;…`). The result can also be downloaded or shared as a 1200 × 630 image card drawn on a canvas. Nothing is sent to a server.

## Group mode

Under each result the self-test shows a short code such as `2101-13`: the four answers as digits (no 0, partly 1, yes 2) and then the ticked warning signs. In a workshop, every participant takes the test on their own phone and reads out their code. The facilitator pastes the codes into `gruppen.html`, one per line, optionally followed by a role such as `styrelse` or `ung deltagare`.

For each question the page shows how the answers split and two numbers. Spread is the standard deviation on the 0 to 2 scale, so 0 means everyone answered alike and 1 means the group is split between no and yes. Role gap is the distance between the highest and the lowest role average. The discussion order sorts the four questions by spread plus role gap, so the group starts where it agrees least. When the gap comes from roles, the page names which role answers higher than which.

From there, one button opens the workshop slides in that order, numbered by that order. The summary prints on one A4 page. A line it cannot read is reported by line number instead of guessed, and a line with two codes is rejected rather than read as one participant with a code for a role. All of this runs in the browser, but the codes and roles are kept in the URL, so they travel with a copied link and stay in the browser history. The page says this before anyone pastes anything.

## Workshop and worksheet

`workshop.html` shows one slide at a time. Arrow keys, space and PageUp/PageDown move, Home and End jump, Esc ends the show. There are 2, 5 and 10 minute timers and a fullscreen button where the browser allows it. Without JavaScript the slides read as an ordinary document.

`arbetsblad.html` turns the checklist into a worksheet with room to write; navigation and buttons disappear in print. One way to use it:

1. Print it, or save it as PDF from the browser.
2. Give each small group one case: one from `fall.html`, or something from their own setting, such as a recent campaign, a consultation or a council meeting.
3. Groups describe the case, tick the warning signs they see, place it on one of the four levels and answer the four review questions.
4. Each group ends with section 5, one concrete step that would move the case towards real influence. Groups that place the same case on different levels usually have the most to talk about, and group mode makes that visible.

The fields can be filled in on screen too, but nothing is saved.

## Motion and accessibility

Motion is on by default for every visitor, including when the operating system asks for reduced motion. That is a deliberate choice, and the tests check it. The pause button at the top right of every header turns motion off; the choice is stored in `localStorage` and survives a reload. `motion.js` runs in `<head>` and sets `<html data-motion="on|off">` before the first paint, and CSS and scripts read only that attribute.

What moves: the four bars of the ladder grow as they scroll into view (a scroll-driven animation, `animation-timeline: view()`, and static in browsers without it), the self-test lights the steps one by one up to the result, the comparison markers drop into place, and workshop slides slide in. With motion off, transitions take no time, the ladder is static and slides cut.

Every page has a skip link. The header controls are 34 px icon buttons whose accessible names are in the page's language. The result card has a text alternative that names the level. Each of the 14 pages is checked with axe-core and for console errors and failed requests.

## How it is built

Plain HTML and one stylesheet, `main.css`, in cascade layers (`reset, tokens, base, layout, components, utilities, print`), with design tokens as custom properties for light and dark. Workshop and group mode have their own small stylesheets. There is no framework and no build step.

| Script | Job |
|---|---|
| `assess.js` | The self-test, comparison, image card and group code |
| `gruppen.js` | Parsing codes, spread and role gaps, discussion order |
| `workshop.js` | Slides, keys, timers, fullscreen, group order |
| `worksheet.js` | The print button |
| `motion.js` | The motion attribute and the pause button |

Each script carries its Swedish strings as defaults. The English pages load `en/i18n.js` first, which overrides them through `window.YW_I18N`.

## Running and testing

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

The tests use Playwright, axe-core and html-validate:

```sh
npm ci
npx playwright install chromium firefox webkit
npm run validate   # html-validate on every page
npm test           # Playwright in Chromium, Firefox and WebKit
```

`npm test` starts its own server on `127.0.0.1:8741`. Besides the page checks, the suite covers the self-test placement, the workshop keys, the English edition, the motion button, a code's round trip from the self-test into group mode, the spreads and order for five participants with roles, and the one-page print of the group summary.

GitHub Actions runs validation and the tests on every push and pull request (`.github/workflows/test.yml`) and deploys to GitHub Pages on every push to `master` (`deploy.yml`).

## Limits

- The contact form has no backend. Submitting it does nothing until a form service or a small server is added.
- The self-test is a prompt for discussion. It does not rate any organisation.
- The constructed cases and the worksheet text are drafts awaiting review.

MIT License, see [LICENSE](LICENSE).
