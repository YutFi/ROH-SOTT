<div align="center">

<img src="docs/assets/banner.png" alt="ROH;SOTT, Harum Sundal Malam: the catalogue on a desktop browser and on an iPhone mockup." width="100%" />

<br />

# ROH;SOTT

**Website for the Harum Sundal Malam collection by ROH;SOTT, a Nusantara Gothic fashion label from Kuala Lumpur.**
A film montage, three sets, a catalogue with prices in Malaysian Ringgit, a size finder and links to preorder or book a fitting.

<br />

[![Live site](https://img.shields.io/badge/Open-yutfi.github.io%2FROH--SOTT-7d1424?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yutfi.github.io/ROH-SOTT/)
[![CI](https://img.shields.io/github/actions/workflow/status/YutFi/ROH-SOTT/ci.yml?style=for-the-badge&label=CI&logo=githubactions&logoColor=white)](https://github.com/YutFi/ROH-SOTT/actions/workflows/ci.yml)
[![No build](https://img.shields.io/badge/No_build_step-0b0909?style=for-the-badge)](#how-it-works)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222?style=flat-square&logo=github&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_previews-f38020?style=flat-square&logo=cloudflare&logoColor=white)

[What's on the site](#whats-on-the-site) · [How it works](#how-it-works) · [Credits](#credits) · [Preview before main](#preview-before-main) · [Workflow](#workflow-branch-pull-request-ci-merge)

<sub>The banner shows real screens of the site. The photographs belong to ROH;SOTT (see [Credits](#credits)).</sub>

</div>

<br />

## What's on the site

| | |
| --- | --- |
| 🎞️ **Opening** | A logo-drawing intro, then a full-screen looping film. It starts muted, with a sound button, because browsers block sound until you tap. |
| 🌺 **Story and About** | The idea behind the collection: the night-blooming sundal malam flower, the Pontianak of Malay folklore, and the label's note on the collection. |
| 🎬 **Montage** | An interlude reel and the two films, tap to play. |
| 👗 **The sets** | Embun (purple), Gelita (black) and Juwita (red). Each has a photo gallery, a poem and its price list. |
| 🛍️ **Catalogue** | Full sets and single pieces (kebaya top, corset, pareo skirt), filterable by sets, kebaya, skirts and corsets, with product galleries and prices in MYR. |
| 📏 **Size finder** | Type bust, waist and hip and get a suggested size from the chart. Works in inches or centimetres. |
| 📝 **Preorder** | Explains how an order works: fill in the form, pay a 50% deposit to confirm, and the order is completed 3 months after confirmation. The buttons open external links. This site does not take payments. |
| 📣 **Follow us** | Instagram, TikTok, booking a 1:1 fitting and collaboration links. |

On phones there is a menu button and a sticky preorder bar. The design follows the notes at the top of `index.html`: ink black, bone and one oxblood accent, with Cormorant Garamond and Jost.

## How it works

```mermaid
flowchart LR
  A["index.html<br/>markup, styles, scripts"] --> B["images/<br/>cropped photos and logo"]
  A --> C["video/<br/>opening loop, interlude, two films"]
  A --> D["Catalogue and size finder<br/>plain JavaScript in the page"]
  A -. "preorder and booking" .-> E["External links"]
```

1. The whole site is one HTML file with its CSS and JavaScript inline. There is no framework and no build step.
2. The catalogue is a list of items in the page script. Filters, galleries and prices are drawn from it.
3. GitHub Pages publishes the `main` branch. Cloudflare builds a preview for every branch.

## Files

- `index.html`: the whole site (no build step)
- `images/`: logo and cropped photos, see `images/README.md`
- `video/`: opening loop and the two films, see `video/README.md`
- `scripts/check-site.mjs`: the asset and script checks that CI runs
- `docs/assets/banner.png`: the banner at the top of this file

## Credits

- The label, the Harum Sundal Malam collection, the designs, the photographs and the films belong to **ROH;SOTT** (Instagram [@rohsott](https://www.instagram.com/rohsott)). The photos in `images/` are cropped from the label's Instagram posts. The interlude and Acts I and II are credited on the site as written and directed by ROH;SOTT, with a poem by doranisafluff.
- This repository is the website only. It was built by Yutfi (YutFi), with commits from Haikal Hakimi (GitHub: HaikalKimi and HaikalHakimi03), who updated the catalogue images, media and links.
- Not for reuse: the photographs, films and designs are not licensed for use outside this site.

## Known limits

- It has been checked in headless Chrome at desktop and phone sizes. Testing on real phones and with a screen reader is not recorded in this repository.
- The site only links to the preorder and booking forms. Orders, deposits and confirmations happen outside the site.

## Preview before main

Every branch is built by Cloudflare (`wrangler preview`, enabled by the `previews` block in `wrangler.jsonc`) so you can look at a change before it goes live. A branch's preview keeps the same address and always shows its latest push.

- Preview of `feature/site-updates`: https://feature-site-updates-roh-sot.arifflutfi003.workers.dev (refresh after each push once the Cloudflare check on the pull request is green)
- The Cloudflare bot comment on the pull request links the exact build of the latest push: https://github.com/YutFi/ROH-SOTT/pull/2
- Live site (`main`): https://yutfi.github.io/ROH-SOTT/

## Workflow: branch, pull request, CI, merge

`main` is the live site, so changes are tested on a branch first.

1. Create a branch from `main` (for example `feature/site-updates`) and push your work there. Never commit to `main` directly.
2. Open a pull request into `main`.
3. CI (`.github/workflows/ci.yml`) runs automatically and checks the HTML (`.htmlvalidate.json`), that every local image/video link exists, and that the inline JavaScript parses. Run the same checks locally with `npx html-validate@9 index.html && node scripts/check-site.mjs`.
4. When CI is green and you have looked at the change, merge the pull request. Merging to `main` publishes the site (GitHub Pages and Cloudflare).

To enforce this, in GitHub go to Settings, Branches, add a rule for `main`, and turn on "Require a pull request before merging" and "Require status checks to pass" (pick `HTML and asset checks`).

