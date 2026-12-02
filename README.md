# TikTok Video Scraper — Engagement, Captions and Media URLs in Python

[![release](https://img.shields.io/github/v/release/2scraper/tiktok-video-scraper?sort=semver)](https://github.com/2scraper/tiktok-video-scraper/releases)
[![tests](https://github.com/2scraper/tiktok-video-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/tiktok-video-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/tiktok-video-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/tiktok-video-scraper/actions/workflows/canary.yml)
[![python](https://img.shields.io/badge/python-3.9%20%7C%203.12-blue)](pyproject.toml)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/engines-Playwright%20%7C%20Selenium%20%7C%20pyppeteer%20%7C%20CDP-informational)](#quick-start)
[![runs without an account](https://img.shields.io/badge/runs%20without-an%20account-brightgreen)](#you-do-not-need-a-key-a-proxy-or-an-account)

**TikTok Video scraper** — an open-source (MIT) Python tool that reads tiktok.com account embed pages and video pages and writes captions, engagement counts, the creation date, the sound, hashtags and mentions, caption tracks and direct media URLs to JSON or CSV. Measured 2026-09-22 from a bare datacentre address with no credentials of any kind, both routes answered HTTP 200 to plain curl and a browser alike, so it needs no key, proxy or account. Use it to build a dataset of an account's recent videos, or compare two runs with `diff_runs.py`.

Extract TikTok videos and their captions — engagement counts, the creation
date, the sound, hashtags and mentions, downloadable caption tracks, direct
media URLs, and TikTok photo posts.

Playwright, Selenium or Puppeteer, or no browser at all. Captcha solving,
proxies and fingerprints are wired in and, on these routes, unnecessary —
see below, with the measurement.

---

## Example output

A video row from `sample_output.json`:

```json
{
  "source": "tiktok.com",
  "scraped_at": "2026-09-22T15:16:46Z",
  "url": "https://www.tiktok.com/@nasa/video/7665075736742530317",
  "sku": "7665075736742530317",
  "title": "Something big just landed on TikTok.",
  "video_id": "7665075736742530317",
  "description": "Something big just landed on TikTok.",
  "created_at": "2026-07-21T20:09:02+00:00",
  "author_username": "nasa",
  "author_id": "7664638705177150477",
  "author_nickname": "NASA",
  "author_sec_uid": "MS4wLjABAAAAU9BRVzC8oCaegVnia8IbqWhPb_-dbU7s00Y3wS1_Nx8g5RUaYvyXrpejgjdxTwd6",
  "author_verified": true,
  "play_count": 1400000,
  "digg_count": 91500,
  "comment_count": 2756,
  "share_count": 3078,
  "collect_count": 6767,
  "repost_count": 0,
  "stats_source": "statsV2",
  "content_type": "video",
  "image_count": null,
  "image_urls": null,
  "image_title": null,
  "duration_seconds": 25,
  "width": 720,
  "height": 1280,
  "ratio": "720p",
  "definition": "720p",
  "video_format": "mp4",
  "video_size_bytes": 3356735,
  "bitrate": 1066942,
  "play_addr": "https://v16-webapp-prime.tiktok.com/video/tos/alisg/tos-alisg-ve-37c799-sg/okRjOkUA6WdCIZ4fGHgZ7vLlpMACrAe2IoIzOf/?a=1988&bti=ODszNWYuMDE6&&bt=1041&ft=-Csk_m.APD12N0BuNn-UxivFSY3W3wv25IcAp&mime_type=video_mp4&rc=NDtpNzczPDo4Nzc6NTw1aUBpM3hlO3c5cm13PDMzZzczNEAtLy5jYzMyNmIxNDMzLjY0YSNzYHFkMmQ0MGNhLS1kMS9zcw%3D%3D&expire=1790263032&l=20260922151647821804D75FFB09575D32&ply_type=2&policy=2&signature=7f3ac2cea4705984e6110fea9d9705d0&tk=tt_chain_token&btag=e000b8000",
  "download_addr": "https://v16-webapp-prime.tiktok.com/video/tos/alisg/tos-alisg-ve-37c799-sg/osBro6wCGRle4f2OAZLAktjZ7CeGUMHgISAOIv/?a=1988&bti=ODszNWYuMDE6&&bt=978&ft=-Csk_m.APD12N0BuNn-UxivFSY3W3wv25IcAp&mime_type=video_mp4&rc=OmZlaDg2Z2ZpOjk7NmY1OEBpM3hlO3c5cm13PDMzZzczNEA0Mi02MmNeXjYxYzFeM2AyYSNzYHFkMmQ0MGNhLS1kMS9zcw%3D%3D&expire=1790263032&l=20260922151647821804D75FFB09575D32&ply_type=2&policy=2&signature=745f50f273932b76ec17a6894312f95a&tk=tt_chain_token&btag=e000b8000",
  "cover_url": "https://p16-common-sign.tiktokcdn-eu.com/tos-useast5-p-0068-tx/oAUhkWfCZC7g6ALj2HZgOeELFvIrALeFYOoGI4~tplv-tiktokx-origin.image?dr=10395&x-expires=1790262000&x-signature=IFV1RMR1NV2aH8HFstRzn%2BPU3Ac%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=no1a",
  "dynamic_cover_url": "https://p16-common-sign.tiktokcdn-eu.com/tos-useast5-p-0068-tx/ogCUKkOrAAd2Hj0YAgL4vokGZeO7Ze6IHICFfg~tplv-tiktokx-origin.image?dr=10395&x-expires=1790262000&x-signature=jPkwOGQO22Q9aB7hGuSa0U%2FgWrw%3D&t=4d5b0474&ps=13740610&shp=81f88b70&shcp=43f4a2f9&idc=no1a",
  "media_expires_at": "2026-09-24T15:17:12+00:00",
  "music_id": "7665075815390645006",
  "music_title": "original sound",
  "music_author": "NASA",
  "music_is_original": true,
  "music_duration_seconds": 25,
  "hashtags": null,
  "mentions": null,
  "subtitle_languages": null,
  "subtitle_url": null,
  "subtitle_format": null,
  "subtitle_source": null,
  "is_ad": false,
  "is_aigc": false,
  "location_created": "US",
  "diversification_labels": [
    "Science",
    "Education",
    "Culture & Education & Technology"
  ],
  "anchor_keywords": null,
  "anchor_types": null,
  "data_source": "embed+video_page",
  "page": 1,
  "position": 1
}
```

Full sample: [sample_output.json](sample_output.json) · 11 rows (10 videos and 1 photo post from @nasa), 57 columns, collected 2026-09-22 (`--url nasa`, enriched from each video's page). Media URLs are signed and expire.

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI). The default transport is plain HTTPS with no browser download; Playwright (primary), Selenium or pyppeteer is the browser fallback — one engine per virtualenv |
| Coverage | tiktok.com video pages and account embed pages: caption, engagement counts, creation date, sound, hashtags and mentions, caption tracks, direct media URLs and photo posts. An account gives its 10–12 most recent videos, not the back catalogue; hashtag feeds and keyword search are refused. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **Nothing.** No key, no proxy, no account, no `.env`, no browser download |
| From a server (datacentre address) | Served: a bare Hetzner address got both routes with HTTP 200 to plain curl and a browser (2026-09-22), and completed the Quick start on 2026-12-02 |
| Through a residential proxy | Worse than no proxy: on TikTok's profile route a plain HTTP client was served on 2 of 9 pool exits, the rest got the WAF "Please wait..." interstitial; a browser through the same exits was served 3 of 3, which is why `--transport auto` falls back to one |
| Optional: 2Captcha Scraper API | with `TWOCAPTCHA_KEY`: volume from many addresses, a specific exit country, no browser of your own — not access |
| Optional: 2Captcha Scraping Browser API | `--cdp-endpoint` (`TIKTOK_CDP_ENDPOINT`), for the browser fallback |
| Captcha solving | Not needed on these routes: the WAF interstitial is a JavaScript challenge with no widget, and a browser clears it |
| Measured | 2026-12-02 at commit `968f918`, a Hetzner datacentre address, no credentials; first on 2026-09-22. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/tiktok-video-scraper
cd tiktok-video-scraper
python3 -m venv venv
./venv/bin/pip install -r requirements.txt -r requirements-playwright.txt
./venv/bin/python playwright_scraper.py --url nasa
```

**One clone, one virtualenv.** The four tiktok-* repos share top-level
module names (`product_parser`, `output_writer`, `playwright_scraper`, …),
so `pip install .` of two of them into one environment makes the second
silently replace the first. The commands above never do that — keep it
that way, and give each repo its own venv.

An account's recent videos, each read from its own page:

```bash
./venv/bin/python playwright_scraper.py --url nasa,zachking --format both
```

Named videos, in parallel — every video has its own address:

```bash
./venv/bin/python playwright_scraper.py --mode video --concurrency 3 \
    --url "7665075736742530317,7686600539525762318,7681723633164717325"
```

`--url` takes a handle, an `@handle`, a profile URL, a video URL, or a bare
19-digit video id. Mixing accounts and videos in one run is **refused**:
they produce rows with different coverage, and a mixed file would need its
`data_source` read row by row to be interpretable.

It writes two files to the current directory (`--out` names the output,
`--format csv` or `both` adds CSV):

* `tiktok_videos.json` — one row per video or photo post;
* `tiktok_videos.meta.json` — `status`, `stop_reason`, which targets
  failed, the window sizes and `why_not_exhaustive`.

If the run does not end with exit 0:

* **exit 3, blocked** — TikTok answered with a challenge, or with an empty
  HTTP 200 body (`empty_success`) where videos should be. `--transport
  auto` already fell back to a browser; through a residential proxy pool,
  try without the proxy.
* **exit 4, zero videos** — TikTok returned no video for any target asked,
  for example a handle with no account.
* **exit 5 or 6, not obtained or partial** — 5: the content was never
  obtained; 6: partial, including a video whose own page could not be read
  (`stop_reason: enrich_incomplete`, listed under `enrich_failures`). See
  [Exit codes](#exit-codes).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

- **An account's window is its 10–12 most recent videos.** The paginated
  feed is refused and the embed route does not paginate, so a run is
  complete for the route and a sample of the account. See
  [Read this before you trust a window](#read-this-before-you-trust-a-window).
- **`play_count` is rounded by TikTok**; likes, comments, shares and saves
  are exact.
- **Every media URL expires**; `media_expires_at` says when.
- **Caption tracks are machine-made** (`ASR` or `MT`).
- **No follower counts**: those are exact only on the profile route, in
  [tiktok-profile-scraper](https://github.com/2scraper/tiktok-profile-scraper).
- **No hashtag feeds or keyword search**: TikTok server-renders no videos
  there. See [Where this repo stops](#where-this-repo-stops).

See [Things that look like bugs](#things-that-look-like-bugs).

## Examples

- [TikTok Video scraper on 2scraper.com](https://2scraper.com/scrapers/tiktok-video-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.
<!-- guide link when published -->

`--no-enrich` (embed rows only, about 6× faster) is described under
[Two sources](#two-sources-and-why-data_source-is-a-column).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-02, `968f918` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.3), no browser download | installs; every flag in the Quick start commands is in `--help` |
| 2026-12-02, `968f918` | Quick start, as written above | the default transport, no key, proxy, account or `.env`, one Hetzner datacentre address | **11 rows** (@nasa's window of 11), each enriched from its video page, `status: complete`, exit 0; the same 57 columns in the same order as `sample_output.json` |
| 2026-12-02, `968f918` | Offline suite | `smoke_test.py`, `.github/ci_checks.py` and `pytest`, core requirements only | passed |
| 2026-09-22 | Access and sources, live | a bare Hetzner datacentre address; a residential pool | both routes HTTP 200 to curl and a browser; seven accounts' windows of 10–12; `--no-enrich` 0.98 s against 5.92 s enriched for 11 videos |
| 2026-10-14 to 2026-11-30 | [Canary](https://github.com/2scraper/tiktok-video-scraper/actions/workflows/canary.yml), weekly | the free job: a bare GitHub runner, no secrets, `--url nasa` and a handle with no account. The paid job: the Scraper API with the `TWOCAPTCHA_KEY` secret | the free job green on every run, the last with 11 videos, all enriched, 1 photo post, `complete`. The paid job red since 2026-10-26: the Scraper API answers HTTP 401 to the stored key — a credential, not the site |

## You do not need a key, a proxy, or an account

Both routes this repo reads are server-rendered and served to anyone.
Measured **2026-09-22** from a bare datacentre address (Hetzner, Helsinki,
AS24940), with no credentials of any kind:

| route | result |
|---|---|
| `GET /embed/@nasa` | HTTP 200, 293,768 bytes, 11 videos with captions and media URLs |
| `GET /@nasa/video/7665075736742530317` | HTTP 200, 392,979 bytes, one video, complete |

Both answer plain `curl` and a browser alike. The default transport is
plain HTTPS; the browser is what `--transport auto` falls back to the
moment the site actually challenges.

**What the paid products buy here**: volume from many addresses, a
specific exit country, and no browser infrastructure of your own. Not
access.

### A residential proxy is worse than no proxy here

This is the opposite of what this family's other repos would lead you to
expect, so it is stated with the numbers. Measured 2026-09-22,
`GET /@nasa` (the profile page, the route tiktok-profile-scraper reads)
with a plain HTTP client:

| exit | served |
|---|---|
| this bare datacentre address (Hetzner, Helsinki) | **3 of 3** |
| a residential pool, nine different exits | **2 of 9** |

The seven that were not served answered HTTP 200 with 1,462 bytes whose
visible text is `Please wait...` — TikTok's **WAF** interstitial
(`SlardarWAF`, a `_wafchallengeid` element, a `waf-aiso/*.js` script). It
is a JavaScript challenge, not a captcha: there is no widget and nothing
for a solver to solve.

**A browser clears it.** Driving Chromium through the very exits that had
just refused a plain HTTP client: **3 of 3 served, 0 still challenged.**

So on this site `--transport auto` is load-bearing rather than insurance.
The run recognises the interstitial as its own state (`waf_challenge`),
counts it as blocked, and starts a browser — which is the measured
remedy. If you are running without a proxy from a clean address, you will
probably never see it.

---

## Read this before you trust a window

**An account's "recent videos" is ten to twelve, and that is all this
route serves.** Measured across seven accounts on 2026-09-22: 10, 10, 10,
10, 11, 11, 12. @khaby.lame's window is 10 videos of the 1,353 that
account has posted.

The paginated feed that would give you the back catalogue is
`/api/post/item_list/`, and it is refused. Asked with a correctly signed
request generated by TikTok's own front end — msToken, X-Gnarly,
X-Dynosaur, device_id all present — over headless Chromium, headful
Chromium, a Windows user agent, after accepting the EU cookie consent, and
through a residential exit in Peru, it answered:

```
HTTP 200   content-type: application/json   content-length: 0
```

every time. Zero video links reached the DOM in any variant. A client that
checks `response.ok` calls that a success and reports an account with no
videos; this repo gives it its own run state (`empty_success`), counts it
as blocked and exits 3.

And the embed route does not paginate: `?page=2` and `?page=3` return the
identical videos **and the payload's own `page` field stays 1** — the
server stating outright which page it served. `--pages` above 1 is refused
rather than silently re-collecting them.

So every run's sidecar carries `window_is_a_sample`, `window_sizes` and
`why_not_exhaustive`, and the closing log says it in words. A run of this
scraper is **complete for the route** and is a **sample of the account**,
and those are different sentences.

---

## Two sources, and why `data_source` is a column

| | `/embed/@handle` | `/@handle/video/{id}` |
|---|---|---|
| videos per request | 10–12 | 1 |
| caption | yes | yes |
| play count | yes, **rounded** | yes, rounded |
| likes, comments, shares, saves | **no** | yes, exact |
| created date | **no** | yes |
| sound | **no** | yes |
| hashtags, mentions | **no** | yes |
| caption track (WebVTT) | **no** | yes |
| media URLs | yes | yes, plus `downloadAddr` |
| duration, dimensions, bitrate | partial | yes |

`--mode videos` reads the embed page and then fetches each video's own
page, which is where everything above comes from. Measured, one account,
11 videos, median of three runs:

```
--no-enrich    0.98 s     caption + rounded play count + media URLs
default        5.92 s     the full row
```

`--no-enrich` is 6× faster and the rows are thin; the run warns you and
`data_source` says `embed` on every one. `diff_runs.py` reports a
difference that comes with a `data_source` difference as `source_changed`
rather than as the site having changed.

---

## The trap that makes text extraction wrong

**Never read a caption's hashtags or mentions out of the caption.**
Measured on 85 entities from real videos, 2026-09-22 — and either half
alone is enough:

**1. The offsets index in UTF-16 code units.** 27 of 85 entities came out
mis-sliced under ordinary Python string indexing. One of them:

```
caption entity        @ProjectRock
Python desc[s:e]      tRock 10.0 🗡      <- wrong
UTF-16 slice          @ProjectRock
```

**2. The text after an `@` is a display name, not a handle.** 14 of 85. A
caption reading `@sadie` is a mention of the account **`sad_i_e`** — and
`@sadie` is *also a real, different account*. Both resolve, with different
ids. So a regex over the caption does not fail loudly; it attributes the
mention to somebody else's live account.

This repo reads `hashtags` and `mentions` from TikTok's own
`textExtra.hashtagName` / `textExtra.userUniqueId` and from `challenges`.
The offsets are not used at all, and the offline suite asserts that the
parser contains no code that slices the caption.

---

## Things that look like bugs

**A photo post is not a broken video row.** TikTok photo mode publishes a
carousel of stills under the same `/video/{id}` URL, with `duration`,
`width` and `height` all 0 and no `playAddr`. 2 of 29 posts measured
across three accounts. Those rows carry `content_type: "photo"`,
`image_count`, `image_urls` and `image_title` — which is a **separate
string from the caption**: on one measured post the caption was "Roman's
first images will be so large…" and the photo title was "What's next for
NASA's Roman Space Telescope?".

**Every media URL expires.** `play_addr`, `download_addr`, the covers, the
caption track and a photo's stills are all signed, and the signature is
re-minted per request. `media_expires_at` is read out of the URL so a
consumer storing one knows how long it has, and `diff_runs.py` tracks none
of the URLs — they would otherwise report every video as changed on every
run.

**`play_count` is rounded and the others are not.** TikTok rounds the play
count in *both* its stats objects, while likes, comments, shares and saves
are exact. A video showing 1,400,000 plays and 91,500 likes has an exact
like count and an approximate play count.

**Captions are machine-made.** 6 of 11 videos on one account carry a
downloadable WebVTT track. Both `subtitle_source` values seen are
machine-generated — `ASR` (speech recognition) and `MT` (machine
translation) — which matters before quoting one as a creator's words.

**An account's follower count is not here.** A video page does carry
`authorStatsV2`, and on that route it is **rounded**: @therock's page says
79,700,000 followers where his own profile page publishes the exact
figure. So this repo carries the author's identity and not their counts —
those live in `tiktok-profile-scraper`, which reads the one route where
they are exact.

---

## Where this repo stops

TikTok's gating is **per-route, not per-site**:

| route | what happens |
|---|---|
| `/embed/@handle`, `/@handle/video/{id}` — this repo | served to everything tried |
| `/@handle` (profile stats) | served — see `tiktok-profile-scraper` |
| `/api/post/item_list/` (the paginated feed) | HTTP 200, `content-length: 0` |
| `/tag/*`, `/search?q=` | **0 videos server-rendered**; the XHR that fills them is refused |
| `shop.tiktok.com/**` | a slide-puzzle captcha — see `tiktok-shop-scraper` |

Hashtag feeds and keyword search are refused **with that reason** rather
than fetched and parsed to nothing.

---

## Exit codes

| code | meaning |
|---|---|
| 0 | ok |
| 1 | crash |
| 2 | bad usage |
| 3 | blocked |
| 4 | zero videos — including "TikTok returned no video for every target asked" |
| 5 | the content was never obtained |
| 6 | partial |

**A run that finds nothing writes nothing.** `--allow-empty` is the
opt-out. Every run that writes output writes `<out>.meta.json` beside it,
recording the status, the stop reason, which targets failed by number, the
window sizes, and `why_not_exhaustive`. A run that FAILED writes neither
file, so the last good output and its own sidecar stay together.

**Exit 6 when asked-for enrichment did not happen.** With enrichment on
(the default), a video whose own page could not be read keeps its embed
row — caption and a rounded play count, nothing else — and the run is
`partial` with `stop_reason: enrich_incomplete`, listing the ids under
`enrich_failures`. `--no-enrich` asks for embed rows and stays complete.

---

## Configuration

```bash
cp .env.example .env
python3 env_config.py      # prints what was picked up, WITHOUT printing secrets
```

Precedence, highest first: an explicit flag → an exported environment
variable → `.env` → the default. A value still carrying a `{placeholder}`
is treated as unset. Variables: `TWOCAPTCHA_KEY`, `TIKTOK_CDP_ENDPOINT`,
`TIKTOK_PROXY`, `TIKTOK_URL`.

---

## The weekly canary

`.github/workflows/canary.yml` runs a real scrape every Monday **from a
bare GitHub runner with no secrets**, and is expected green. That is the
README's central claim under test every week: if TikTok puts the embed or video
route behind a challenge, the badge goes red on the next weekly run. The same job
checks that a handle with no account exits 4.

A second job runs the paid Scraper API path on the same schedule and on a
manual dispatch. It needs the `TWOCAPTCHA_KEY`
repository secret and fails, naming that secret, when it is absent: a
skipped check is not a passing one.

---

## FAQ

### Does TikTok have a public API?

This repository does not use one. It reads two server-rendered pages TikTok
serves to anyone — an account's embed page (`/embed/@handle`) for its recent
videos, and each video's own page for the full row — with a plain HTTPS
request, and falls back to a browser only when TikTok challenges.

### Is there a TikTok Video scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Do I need a key or a proxy?

No. On 2026-09-22 a bare datacentre address with no credentials got both
routes with HTTP 200, and on 2026-12-02 the Quick start completed from a
Hetzner server with no key, proxy or `.env`. A residential proxy made
TikTok's profile route worse: a plain HTTP client was served on only 2 of 9
pool exits.

### Is it legal to scrape tiktok.com?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but TikTok's terms of service, copyright in the videos and
captions, and data-protection law differ between countries. The tool reads
only pages TikTok serves to anyone and does not log in. Keep the request
rate low and do not collect personal data without a lawful basis.

### Why does TikTok block headless browsers or datacenter IPs?

On these routes it did not: a datacentre address was served to curl and a
browser alike. The refusals measured were elsewhere — the WAF "Please
wait..." interstitial for a plain HTTP client on residential pool exits (a
browser cleared it), an empty HTTP 200 body from the paginated feed, and no
server-rendered videos on hashtag and search pages. TikTok gates per route,
not per site; see [Where this repo stops](#where-this-repo-stops).

### How do I run the TikTok Video scraper on a server?

Exactly as in the [Quick start](#quick-start): the default transport needs
no browser, display, key, proxy or `.env`, and the weekly canary runs it
that way on a bare GitHub runner. Give the repo its own virtualenv. Branch
on the exit code and on `status` in the `.meta.json`.

### What fields does the scraper return?

57 columns per video, in the same order in JSON and CSV: the video's id,
URL, caption and `created_at`; the author's username, id and verification;
`play_count` (rounded), `digg_count`, `comment_count`, `share_count`,
`collect_count`; `content_type` with a photo post's images; duration,
dimensions and media URLs with `media_expires_at`; the sound; `hashtags` and
`mentions`; the caption track; and `data_source`. See
[Example output](#example-output).

### How often does it break when tiktok.com changes?

A weekly canary reads @nasa's videos and a handle with no account from a
bare GitHub runner with no secrets; it was green on every run from
2026-10-14 to 2026-11-30. Its separate Scraper API job is red since
2026-10-26 because the stored key is refused, not because of the site.

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Weibo scraper](https://github.com/2scraper/weibo-scraper) — Hot feed, account timelines and post comments…
- [YouTube scraper](https://github.com/2scraper/youtube-scraper) — Comment threads, replies, video metadata and search
- [Facebook Ads scraper](https://github.com/2scraper/facebook-ads-scraper) — Ads from Meta Ad Library keyword and advertiser searches
- [Facebook scraper](https://github.com/2scraper/facebook-pages-scraper) — Public Facebook Pages — contacts, followers, owner…
- [Instagram scraper](https://github.com/2scraper/instagram-scraper) — Public profiles, posts and Reels, read logged out
- [Snapchat scraper](https://github.com/2scraper/snapchat-scraper) — Public Snapchat profiles, Spotlight engagement and story…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

## Contributing

```bash
python3 smoke_test.py       # the offline suite — no network, no browser needed
python3 -m pytest
```

The suite also holds a fixture every repo in this family holds: the
material the 2Captcha Scraping Browser's auto-solve extension
injects into every page it loads. Measured 2026-09-22 on a real
`--cdp-endpoint` fetch of a page TikTok served — 16 `chrome-extension://`
tags, 4 `hunter.js`, and `cf-turnstile` once. That last one is the trap:
carried as a marker, it reports a blocked run on a perfectly good page
over a paid connection. This repo does not carry it, and the check splices
the injection into every served fixture to keep that true rather than
accidental.

---

## Licence

MIT. See `LICENSE`.

Captcha solving, the Scraping Browser API, proxies and fingerprints are
four separately-billed [2Captcha](https://2captcha.com) products behind one
key. This repo needs none of them for its own routes, and says so above
with the measurement.
