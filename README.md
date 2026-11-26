# The World Today — 26 November 2026

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/dayromadhon/makefun-news-image-20261126-01/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/dayromadhon/makefun-news-image-20261126-01/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A newspaper front page summing up the world news of **Thursday 26 November 2026**,
built for the [news-image-20261126 bounty](https://make.fun/bounty/news-image-20261126)
on make.fun.

## The day in the image

- **Lead — The Gulf:** the Houthis say they hit Saudi Arabia's Ras Tanura refinery,
  the kingdom's largest; satellite images show thick black smoke, Saudi defences
  say they shot down four drones, and oil prices jumped more than 2%.
- **Korea:** Kim Jong Un, inspecting nuclear facilities, says North Korea should
  deploy tactical nuclear weapons across more domains and expand production of
  nuclear material (reported by KCNA on Thursday).
- **India:** tributes in Mumbai mark the 18th anniversary of the 26/11 terror
  attacks, as the country also celebrates Constitution Day.
- **The Pacific:** Solomon Islands signs a security treaty with Australia in
  Canberra, naming Australia its primary security partner and ruling out any
  foreign military base.
- **Also reported:** US tariff plan for 14 trading partners, Ukraine's overnight
  strikes on two Russian oil refineries, a second Hamas security chief killed in
  Gaza in 24 hours, Gukesh vs Sindarov in the World Chess Championship, and
  Pakistan's first astronaut now aboard China's Tiangong station.

Every story was checked against reporting from 26 November 2026 before it was
drawn. Two leads from early research were checked and dropped: BepiColombo
entered Mercury orbit on 21–22 November, not the 26th, and the Sooryavanshi
double century was played on 24 November.

## How it is made

`page.html` is the front page — hand-written HTML/CSS with original SVG
illustrations drawn for each story (no photographs, no generated images).
It was rendered to `entry.png` (1024×1024) with a headless Chromium screenshot
in this session. `main.ts` (Node 22, standard library only) simply copies
`entry.png` to the output directory, so both runs write identical bytes:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

<sub>Entered on [make.fun](https://make.fun/?ref=sf3mmt2f&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
