# Heijns Family Tree Plan

What's specific to the Heijns/Heyns family in the interactive tree: its files, what's unusual about them, and how this page shows them. How the tree itself works is in [tree/PLAN.md](../tree/PLAN.md), and how to run and embed it in `tree/AGENTS.md`. Research into the oldest part of the family is in [heine/PLAN.md](../heine/PLAN.md).

This page is public, so leave out living people here. Details about them belong in the private `gedcom/heijns/README.md`.

## The tree on this page

**Status:** built.

- `index.html` shows the tree from `/tree/` under the page title, as part of the page rather than in an iframe.
- It opens on Heijns4, on the person set for that file in the `<select>` in `tree/index.html`. To start with someone else or in another view, use `data-family-tree="ged=Heijns4&person=I312327623101&view=tree"`.
- A link such as `#ged=Heijns4&person=I312327623101` in the page's text shows that person in the tree (here Willem Wijnant Heijns). Links to parts of the page, such as `#willem`, leave the tree as it is.
- It's under the title rather than above it, because the page's dark mode and full screen buttons are in the top right corner.

## The family files

Measured from the files in `gedcom/heijns/`. The expected counts are also in `tree/js/tests.js`, so update both when a file changes.

| File | People | In the largest connected family | With a birth year | No birth or death year | Birth years |
|---|---|---|---|---|---|
| Heijns4 (default) | 498 | 481 | 298 | 189 | 1500–2005 |
| Heijns3 | 403 | 385 | 234 | 165 | 1620–2005 |
| Heijns2 | 385 | 369 | 221 | 159 | 1646–2005 |
| Heijns1 | 380 | 364 | 216 | 159 | 1646–1995 |
| Gerrit-Heyns | 264 | 264 | 124 | 138 | 1824–1995 |
| Heyns-Smets | 275 | 273 | 83 | 127 | 1494–1736 |
| heynlen | 16 | 16 | 14 | 2 | 1673–1748 |

heynlen is only on [its own page](heynlen/), which it was made from, and in the tree's dropdown only there (`data-unlisted` in `tree/index.html`), since nothing links that family to this one.

- **Loops:** only Heyns-Smets has any (3). In the others, every relationship can be drawn without lines crossing.
- **Missing dates:** about 40% of people in Heijns4 have none.
- **Repeated names:** three people are named Frederik Heijns, for example.
- **Partners:** nobody has more than two.
- **One long family line:** 322 of the 403 people in Heijns3 belong to it, so Time view starts partly folded.
- **Text and dates:** the files use UTF-8, Windows-1252 and UTF-16, and dates such as `18 Feb. 1854`, `Nov 17, 1888`, `ABT JAN 1629` and `15 SEP` (no year).
- **Portraits:** only a few exist. They're listed in `tree/js/portraits.js`.
