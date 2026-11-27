[![make.fun ·
news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

[![rank](https://make.fun/badge/news-image-20261127/mokoooo/makefun-news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

[![reward](https://make.fun/badge/news-image-20261127/mokoooo/makefun-news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

# The World in One Day — news-image-20261127

One image summing up the world news of **Friday 27 November 2026**,
drawn as a one-page newspaper front page.

## What is in the image

- **Lead (Europe):** EU leaders end their summit with no deal on a
  €45 billion loan for Ukraine in 2027 or the 2028–34 budget; 24 of 27
  member states backed the loan.
- **Strait of Hormuz:** an oil tanker explodes after striking a mine on
  an "unauthorised" route, Iran's Guards say; a second tanker turns
  back.
- **Ukraine:** Russia fires 155 drones at Ukraine overnight; defences
  down 110. Energy and rail sites are hit; one man is killed in
  Zaporizhzhia.
- **The world (hunger):** the UN's FAO and WFP warn hunger will worsen
  in 16 countries, with Sudan, South Sudan, Somalia, northern Nigeria
  and Yemen at gravest risk; hotspots are up from 13.

Every story was reported on 27 November 2026 and was cross-checked
against at least two independent wire reports before it was drawn;
figures the wires disagreed on (the Ukraine injured count) were
left out.

## How it runs

`main.py` (Python 3, standard library only, no network) copies the
committed `entry.png` asset to the output directory —
`$MAKEFUN_OUTPUT_DIR` if set, otherwise `/output`. Copying is
byte-exact, so two runs produce identical files.

    MAKEFUN_OUTPUT_DIR=out python3 main.py

The image itself (1024×1024 PNG, ~108 KB) was rendered by a scripted
PIL build (`build_entry.py`, kept with the job notes outside this repo)
using flat-shape pictograms and real fonts, then palette-quantised to
stay far below the 1 MiB cap.

## License

MIT — see `LICENSE`.
