[![news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/c/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/Luis-00004/news-image-20261205/rank.svg)](https://make.fun/c/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/Luis-00004/news-image-20261205/reward.svg)](https://make.fun/c/news-image-20261205)

# Saturday 5 December 2026 — One Page, One Day

One image that sums up Saturday 5 December 2026: a broadsheet front page
with 45 stories from that day alone — 3 lead stories, 12 in the middle
band, 30 more in the list — across 7 regions and 14 fields, with a map
pinning the first 15, a timeline of the day in UTC, and a date-check box
for the older news deliberately left out.

## The three biggest stories

1. **Russian strikes kill four in Kyiv and Kaniv** — missiles hit Kyiv and
   Kaniv, closing the road across the Dnipro dam; all 25 cruise missiles
   were shot down and 123 drones flew.
2. **Bitcoin crashes to $41,399** — down 13.8% in a day to its lowest
   since January 2024, as $3.79bn of leveraged positions were liquidated.
3. **Tunnel fire in Fujian kills 26** — a truck caught fire in the Jikeng
   Tunnel; CCTV reported it on Saturday.

## What is on the page

- **Masthead** — Saturday 5 December 2026, in a deep garnet red for the
  odd date, with the day in numbers: 4 killed in Kyiv/Kaniv, $41,399 for
  Bitcoin, 26 dead in Fujian, 600,000+ Russian troops killed per MI6, and
  1.1M Gambia voters.
- **Top stories** — Kyiv/Kaniv, Bitcoin, and the Fujian tunnel fire, each
  with its own illustrated panel.
- **Middle band** — Mangione's 25-year plea, the Zaporizhzhia Christmas
  tree drone strike, the MI6 chief's Doha speech, Gaza's flooded camps,
  the Riyadh missile interception, the F-16 friendly-fire claim, the Doha
  Forum, Gambia's marble vote, the Plateau State attacks, Marchand's
  400m IM world record, Australia's heatwave, and the courts clearing the
  way for the Fort Hood firing-squad execution (set, not yet carried out).
- **Map** — every lead and medium story pinned at its real place, with
  leader lines where pins would collide.
- **Date check** — the older stories left out on purpose, from Spain's
  29 November election to John Bolton's 4 December sentence.
- **Also on** — 30 more stories, from the Kremlin's Ukraine-talks demand
  to Guterres receiving the Doha Forum Award, each with its country's flag.

## How it was made

The page is drawn by a Python script (`build_news_image_20261205.py`,
kept outside this repository) with the Pillow library: every word is
rendered by code, the three lead panels are generated illustrations
without text, and the middle-band scenes are drawn by code. The build is
deterministic — two runs write identical bytes. The entry program,
`main.ts`, only copies the finished `entry.png` to the output directory
after checking it is a whole 1024x1024 PNG under 1 MiB.

## Sources

Reuters, AP, BBC, CNN, Al Jazeera, Guardian, GOV.UK, QNA, SwimSwam,
and others, as credited on each story. Every story here happened, or was
first reported, on Saturday 5 December 2026; where a story was first
reported on Saturday but the event was earlier, the page says so
("reported Saturday", "early Saturday", "before dawn on Saturday",
"named Friday night").

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/entry.png`, the 1024x1024 front page.
