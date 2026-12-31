# IEUStudia usage

Updated 2026-12-30, from GitHub's download counters (kept every day since 2026-12-16). How the counting works, and what it misses: [below](#how-to-read-this).

| Active copies | |
|---|---:|
| on 2026-12-30 | 0 |
| on 2026-12-30, every version (`active.txt`) | - |
| this week so far (2026-W53) | 0 |
| last week (2026-W52) | 0 |
| this month so far (2026-12) | - |
| last month (2026-11) | - |

![Active copies a day and a week](usage.svg)

## Week by week

| Week | Active copies | New installs | Installer downloads |
|---|---:|---:|---:|
| 2026-W53 (so far) | 0 | 0 | - |
| 2026-W52 | 0 | 0 | - |

## Parts used, week by week

How many copies used each part at least once that week.

| Part | 2026-W52 (so far) | 2026-W51 | 2026-W50 | 2026-W49 | 2026-W48 | 2026-W47 |
|---|---:|---:|---:|---:|---:|---:|
| Asked a question in a chat | 0 | 0 | - | - | - | - |
| Used the mic | 0 | 0 | - | - | - | - |
| Transcribed a lecture | 0 | 0 | - | - | - | - |
| Made a video plan | 0 | 0 | - | - | - | - |
| Made a study guide | 0 | 0 | - | - | - | - |
| Made a cheatsheet | 0 | 0 | - | - | - | - |
| Made a review sheet | 0 | 0 | - | - | - | - |
| Made a quiz | 0 | 0 | - | - | - | - |
| Made flashcards | 0 | 0 | - | - | - | - |
| Took a quiz | 0 | 0 | - | - | - | - |
| Studied flashcards | 0 | 0 | - | - | - | - |
| Opened an exam's page | 0 | 0 | - | - | - | - |
| Opened the Calendar | 0 | 0 | - | - | - | - |
| Exported something | 0 | 0 | - | - | - | - |

## Copies per version on 2026-12-30

Not known yet (it needs two days of snapshots).

## How to read this

- **Copies, not people.** Each number counts copies of IEUStudia, not students: one student with IEUStudia on two
  PCs is 2.
- **Only copies that count in.** A copy run from source, the portable zip, a copy with *Count me in, anonymously*
  turned off, and a PC that was offline that day are not here, so the real use is higher.
- **How a copy is counted.** An installed copy downloads a tiny file from the
  [counts release](https://github.com/mirzaisi/IEUStudia/releases/tag/counts): `day.txt` at most once a calendar day,
  `week.txt` once a week, `month.txt` once a month, `install.txt` once after its setup (an update is not an install),
  and once a week one `f-<part>.txt` for each part used the week before. GitHub counts the downloads of each file;
  this page is the difference between two days' totals. No ID and nothing about the student is sent; GitHub sees the
  address of any download, as with any file on GitHub. Details: the README's
  [Privacy](https://github.com/mirzaisi/IEUStudia#privacy) section, the code: `src/studia/usage.py`.
- **A few downloads can be bots** or someone opening a file's link by hand. The maker's own copy counts too.
- **Parts used** are counted in the week after their use (that is when a copy sends them), so the latest week fills
  in over the following week. "Copies" there means copies that used that part at least once that week.
- **Installer downloads** include updates the app downloads itself, so they are more than new installs.
- **Copies per version** come from each version's own `active.txt` (once a day): what the copies that counted in
  ran that day.
- **Copies older than 5.0** download only `active.txt`, so they are only in the "every version" row and the
  version table. Until most copies run 5.0, that row is the better daily number.
- The snapshot is taken every day at 00:17 in Türkiye; GitHub sometimes runs it late, which moves a few counts into
  the next day. A day without a snapshot shows "-" in every figure that needs it. The raw numbers are in
  [data/usage.csv](data/usage.csv).
