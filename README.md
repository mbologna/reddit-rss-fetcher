# reddit-rss-fetcher

[![CI](https://github.com/mbologna/reddit-rss-fetcher/actions/workflows/ci.yml/badge.svg)](https://github.com/mbologna/reddit-rss-fetcher/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/mbologna/reddit-rss-fetcher/graph/badge.svg)](https://codecov.io/gh/mbologna/reddit-rss-fetcher)
[![release](https://img.shields.io/github/v/release/mbologna/reddit-rss-fetcher?sort=semver)](https://github.com/mbologna/reddit-rss-fetcher/releases)
[![Python](https://img.shields.io/badge/python-%E2%89%A53.15-blue?logo=python&logoColor=white)](pyproject.toml)
[![image](https://img.shields.io/badge/image-ghcr.io%2Fmbologna%2Freddit--rss--fetcher-blue?logo=docker&logoColor=white)](https://github.com/mbologna/reddit-rss-fetcher/pkgs/container/reddit-rss-fetcher)
[![uv](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/uv/main/assets/badge/v0.json)](https://github.com/astral-sh/uv)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Checked with mypy](https://www.mypy-lang.org/static/mypy_badge.svg)](https://mypy-lang.org/)
[![security: bandit](https://img.shields.io/badge/security-bandit-yellow.svg)](https://github.com/PyCQA/bandit)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](https://docs.renovatebot.com/)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-%23FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)
[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json)](https://github.com/mbologna/python-app-template)

reddit-rss-fetcher builds [RSS](https://en.wikipedia.org/wiki/RSS) feeds of your [Reddit](https://www.reddit.com/) front page and of chosen subreddits, and archives each subreddit post as a [Markdown](https://en.wikipedia.org/wiki/Markdown) file. In production it writes the files to a [Google Cloud Storage](https://cloud.google.com/storage) bucket and serves them from a [FastAPI](https://fastapi.tiangolo.com/) service on [Cloud Run](https://cloud.google.com/run) that requires a token. Without a bucket it writes to a local directory, for development.

## Why it exists

Reddit used to publish a private RSS feed of each user's front page (`reddit.com/.rss?feed=TOKEN&user=USERNAME`). Added to a feed reader such as [Feedly](https://feedly.com/), it lagged by hours, between Reddit throttling aggregators and Feedly's own polling interval. On 2026-11-13 Reddit stopped serving RSS altogether.

This project reads the front page and subreddits through the Reddit API with [PRAW](https://praw.readthedocs.io/) and writes static RSS files, so the feed reader subscribes to a URL you control. Reddit is also closing its public Data API. It has refused new apps since 2026-10-31, starts closing access on 2027-01-12 for apps not registered at <https://developers.reddit.com/app-registration>, and closes it to the rest in March 2027, on a day it has not yet named. The project stops working then; [End of life](#end-of-life) covers what follows.

## What it writes

- `reddit-front-page.xml`, posts from the account's front page, with the subreddit as each item's byline: one new post a subreddit a day by default, each kept for `FRONT_PAGE_KEEP_HOURS` (48 by default), up to 150 items, dated by when it entered the feed. [The front page feed](#the-front-page-feed) has the rules. `front-page-state.json` records those posts between runs.
- `{subreddit}.xml` for each subreddit in `SUBREDDITS`: its top posts for `TOP_PERIOD`. Each item links to the Reddit thread and to an `archived copy`, `{subreddit}/{hash}.md`, holding the title, date, author, URL and self text. Archived files older than `ARCHIVE_DAYS` are deleted.
- Each item shows the post's images above its text: a gallery's first 20 images in order, a video's preview frame with a link to the video, or a link's preview image. Images use Reddit's rendition at most 1,080 px wide, and the first is also the item's `media:thumbnail`.
- Items are laid out as [feed-refinery](https://github.com/mbologna/feed-refinery)'s, so every feed reads alike: the images, the post's text cut to about 800 characters (at its last whole paragraph or sentence), a line with the link labelled with its site and the reading time, as `example.com · ●●○ 6 min read`, the top comment as Reddit ranks them (past stickied, deleted or removed ones) cut to about 300 characters, with a link to it, then `12 comments · 340 points · r/python` (with `archived copy` in subreddit feeds), the comments linking to the thread. The dots tell the length at a glance: `●○○` up to 3 minutes, `●●○` up to 7, `●●●` longer.
- A link post's reading time is the linked page's: the words of its first `<article>` or `<main>` with paragraphs (else of all its paragraphs) at 230 a minute, left out under 200 words, for a page that isn't HTML and when it fails to load 3 times. Links to Reddit, images and videos have nothing to read, so they get none. Each page is read once, at most 40 new ones a cycle; `reading-times.json` keeps the counts for as long as a feed lists the link. A self post's reading time is its whole text's, left out when the item shows 90% or more of it.
- `last-run`, a UTC ISO 8601 timestamp, written only after a cycle in which no step failed. A failed step does not stop the others.

```
output/
  reddit-front-page.xml      front page feed
  reddit-front-page          extension-less copy, for Feedly
  front-page-state.json      posts in the front page feed and when each first appeared
  reading-times.json         word counts of the pages link posts point to
  {subreddit}.xml            top posts feed
  {subreddit}/{hash}.md      archived post
  last-run                   time of the last cycle with no failed step
```

## The front page feed

Each fetch reads the top `FRONT_PAGE_LIMIT` (25 by default) hot posts of the front page. A feed reader shows each post once, however long the feed keeps it, so the number of posts the feed admits sets how many items a day arrive; `FRONT_PAGE_KEEP_HOURS` does not.

Of the posts it reads, the feed admits a subreddit's highest-ranked new post, then no other new post from that subreddit until a fetch at least 23 hours later. The window is an hour short of a day so that the fetch a day later counts even when it starts a few seconds early. `FRONT_PAGE_PER_SUBREDDIT` sets how many new posts a subreddit gets in that window; `0` admits every post. A post left out is not stored, so a later fetch can still admit it. An admitted post stays for `FRONT_PAGE_KEEP_HOURS` after it entered, or for as long as it is on the hot list, so a reader that was offline between two fetches still gets posts that came and went.

Big subreddits enter the hot list near its top and niche ones lower down, so reading fewer posts drops the niche subreddits first. One account's front page over 48 hours (2026-11-22 to 24), with the top 25 read every two hours:

| Rule | Items a day | Subreddits (of 46) | Share of the three biggest |
|---|---|---|---|
| Top 25, every post | 74 | 46 | 17% |
| Top 10, every post | 30 | 21 | 42% |
| Top 25, one a subreddit a day | 34 | 46 | 9% |
| Top 25, two a subreddit a day | 55 | 46 | 11% |

The first row is counted from `front-page-state.json`. The others filter the same posts by the rank at which each entered the list, so the top-10 row is a lower bound. Across fetches the cap admits whichever post comes first: in 26 of the 68 slots, a later post from the same subreddit entered the list higher than the one admitted. Admitting those as well would have brought 48 items a day.

Each fetch logs how many posts it listed, admitted and left out, and how many the feed holds, then the listing itself as JSON: `[post ID, subreddit, rank, 1 if in the feed]` for each post. Replayed from the logs, the listings give each post's rank over time, including the posts the cap left out.

The cap stays first come. A hold window, which waits a few hours and then admits the subreddit's best post seen so far, was replayed against 68 listings from 2026-11-25 to 30. The replay, seeded with the live decisions until 2026-11-26, reproduced every live first-come decision. It ranks each post by the best rank it reached, and counts a slot as a miss when a later post from the same subreddit, never admitted, ranked higher:

| Rule | Items a day | Slots with a better post missed | Mean best rank | Mean delay |
|---|---|---|---|---|
| First come | 34 | 22% | 13.4 | 2.7 h |
| Hold 2 hours | 32 | 24% | 13.2 | 4.4 h |
| Hold 4 hours | 31 | 26% | 13.0 | 5.9 h |
| Hold 6 hours | 31 | 27% | 12.7 | 7.6 h |

Waiting longer misses more, not fewer: in every listing the hot list held at most one post a subreddit, so a window only compares a post with the ones that replace it, and the better post mostly comes after the window closes. The best rank gains less than one place out of 25 for hours of delay, and the feed exists to beat a feed reader's lag. Admitting the missed posts without delay takes `FRONT_PAGE_PER_SUBREDDIT=2`, at more items a day. Counted from the logs, the live feed brought 34 to 39 new items a day from 2026-11-26 to 29.

## Quick start

```bash
cp .env.example .env   # fill in the Reddit credentials and SUBREDDITS
docker compose up --build
# feeds appear in ./output/
```

[Docker Compose](https://docs.docker.com/compose/) builds the image and runs the fetcher in local mode, writing to `./output` every `FETCH_INTERVAL_HOURS`. `docker-compose.yml` passes every fetcher variable in `.env` to the container except `GCS_BUCKET` (Compose runs local mode) and `OUTPUT_DIR` (fixed at `/output`, where `./output` is mounted). An unset or empty optional variable takes its default. Nothing serves the files in local mode, and archived-copy links are `file://` paths unless `BASE_URL` is set.

The container runs as uid `1000`. If `./output` already exists with another owner, run `chown -R 1000:1000 output` (or delete it and let Docker create it) before starting.

To get a client ID and secret, create a "script" app at <https://www.reddit.com/prefs/apps>.

## Commands

The package installs three console scripts:

- `reddit-rss-fetcher`, the image's command: `MODE=server` runs `reddit-rss-server`, anything else runs `reddit-rss-fetch`.
- `reddit-rss-fetch`: with `GCS_BUCKET` set, runs one cycle and exits; without it, writes to `OUTPUT_DIR` and repeats every `FETCH_INTERVAL_HOURS`.
- `reddit-rss-server`: the FastAPI service, run by [Uvicorn](https://uvicorn.dev/) on `0.0.0.0`, port `$PORT` (Cloud Run sets it; default `8080`).

## Configuration

### Fetcher

| Variable | Required | Description |
|---|---|---|
| `REDDIT_CLIENT_ID` | yes | OAuth client ID of the Reddit script app |
| `REDDIT_CLIENT_SECRET` | yes | OAuth client secret |
| `REDDIT_USERNAME` | yes | Reddit account; its front page is the feed |
| `REDDIT_PASSWORD` | yes | Password of that account |
| `REDDIT_TOTP_SECRET` | no | TOTP secret (not a one-time code) if the account has two-factor authentication; the fetcher appends the current code to the password |
| `SUBREDDITS` | for the archiver | Comma-separated subreddits to archive; unset, the archiver is skipped |
| `BASE_URL` | for the archiver | Public base URL of the server, used in archived-copy links |
| `SERVE_TOKEN` | with the server | Appended to archived-copy links, because the server serves the archive only with the token |
| `GCS_BUCKET` | for GCS mode | Bucket to write to. Set, `reddit-rss-fetch` runs one cycle and exits |
| `OUTPUT_DIR` | no | Output directory without `GCS_BUCKET` (default `/output`) |
| `FETCH_INTERVAL_HOURS` | no | Hours between cycles without `GCS_BUCKET` (default `12`) |
| `ARCHIVE_DAYS` | no | Days to keep archived Markdown files (default `30`) |
| `TOP_PERIOD` | no | Period for top posts: `hour`, `day`, `week`, `month`, `year` or `all` (default `week`) |
| `TOP_LIMIT` | no | Top posts per subreddit (default `25`) |
| `FRONT_PAGE_LIMIT` | no | Hot posts read from the front page on each fetch (default `25`) |
| `FRONT_PAGE_PER_SUBREDDIT` | no | New front-page posts admitted per subreddit a day (default `1`; `0` admits every post) |
| `FRONT_PAGE_KEEP_HOURS` | no | Hours a front-page post stays in the feed after it first appeared (default `48`); a post still on the hot list always stays |

### Server

| Variable | Required | Description |
|---|---|---|
| `MODE` | for the image's command | `server` makes `reddit-rss-fetcher` start the server |
| `GCS_BUCKET` | yes | Bucket holding the fetched files |
| `SERVE_TOKEN` | yes | Token required in the `?token=` query parameter of every file |
| `FETCH_TOKEN` | for `/fetch` | Token required by `POST /fetch`. It is separate from `SERVE_TOKEN`, so whatever triggers fetches cannot read the feeds; unset, `/fetch` answers 503 |
| `STALE_AFTER_HOURS` | no | Age of `last-run` at which `/health` answers 503 (default `7`: three missed two-hour cycles) |
| `PORT` | no | Listening port (default `8080`) |

`POST /fetch` runs the fetcher in the server process, so the server also needs the fetcher's variables.

## The server

A single Cloud Run service with `MODE=server` serves the feeds and runs the fetches:

```
POST /fetch                                run a fetch cycle (body: {"token": "FETCH_TOKEN"})
GET  /health                               no token; 200, or 503 when last-run is stale or missing
GET  /reddit-front-page?token=TOKEN        the front page feed
GET  /reddit-front-page.xml?token=TOKEN    the same
GET  /{subreddit}/{hash}.md?token=TOKEN    an archived post
GET  /reddit-front-page                    401, no token
```

Any path is read from the bucket, and a path whose last segment has no extension gets `.xml` appended. A missing file answers 404. Without the token every path but `/health` answers 401, so a stranger learns nothing about which paths exist; the service publishes no API docs or OpenAPI schema.

Every response carries `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and a `Content-Security-Policy` that lets nothing run or frame the files. Files are `Cache-Control: private, no-cache`, because their URL holds the token; errors and `/health` are `no-store`.

`POST /fetch` runs a full cycle synchronously. It answers 200 when every step succeeded, 500 when one failed, 409 when a cycle is already running and 401 for a wrong token. Any scheduler that can send a POST can trigger it; mine is a [Cloudflare Workers Cron Trigger](https://developers.cloudflare.com/workers/configuration/cron-triggers/) every two hours.

`/health` answers `GET` and `HEAD` with `{"status":"ok","last_run":"…"}`, or with 503 and `{"status":"down","problems":[…]}` once `last-run` is older than `STALE_AFTER_HOURS` or absent.

The Cloud Run service, its bucket and IAM are managed with [OpenTofu](https://opentofu.org/) in a separate, private repository.

## Docker image

CI publishes the image to the GitHub Container Registry for `linux/amd64` and `linux/arm64` on every push to `main` that changes it:

```
ghcr.io/mbologna/reddit-rss-fetcher:latest
ghcr.io/mbologna/reddit-rss-fetcher:sha-<commit>
```

The same run deploys that image to the Cloud Run service by its digest; the `sha-<commit>` tags of the last five versions are the rollback window. Images carry only those two tags and no version number, and there is no copy on Docker Hub.

The image runs as uid `1000`, has no pip, and writes only to `/tmp` and `/output`, so its root filesystem can be read-only.

A push to `main` that fixes a CVE, a `fix(security)` commit or a Dockerfile base image update that drops fixable HIGH or CRITICAL findings, tags a release at once ([Versioning](#versioning)).

## Development

```sh
uv sync
uv run pytest                     # with the coverage gate from pyproject.toml
uv run ruff check . && uv run ruff format --check .
uv run pre-commit install         # the same checks before each commit
docker build -t reddit-rss-fetcher .
```

The project uses [uv](https://docs.astral.sh/uv/), [Ruff](https://docs.astral.sh/ruff/) and [pytest](https://docs.pytest.org/); tests mock PRAW and the bucket. CI fails when coverage drops below `fail_under` in `pyproject.toml`, now 99.4%. The [pre-commit](https://pre-commit.com/) hooks also run [mypy](https://mypy-lang.org/), [Bandit](https://bandit.readthedocs.io/) and [hadolint](https://github.com/hadolint/hadolint).

Dependencies resolve only to releases at least 7 days old (`exclude-newer`
in `pyproject.toml`), and the image installs exactly what `uv.lock` pins.
To take a CVE fix released less than 7 days ago, add the package to
`exclude-newer-package` under `[tool.uv]` as `<name> = false`, run
`uv lock --upgrade-package <name>`, and remove the entry once the release
is a week old.

The skeleton (Dockerfile, CI, lint and test configuration) comes from the
[Copier](https://copier.readthedocs.io/) template
[python-app-template](https://github.com/mbologna/python-app-template),
recorded in `.copier-answers.yml`; [Renovate](https://docs.renovatebot.com/)
proposes its updates as pull requests, and `uvx copier update` applies one
by hand.

## Why not an existing tool

- Reddit itself no longer serves `.rss` feeds: they answer 404.
- [RSSHub](https://docs.rsshub.app/), which builds feeds for sites without one, has no Reddit route.
- [RSS-Bridge](https://github.com/RSS-Bridge/rss-bridge)'s RedditBridge uses app-only OAuth, so it can't read the front page as the logged-in user. It also has no galleries and no archive.
- [Redlib](https://github.com/redlib-org/redlib), an alternative Reddit front end, works by impersonating the official app, against Reddit's terms.
- Every option built on the API, this one included, ends when Reddit's Data API closes, by March 2027.

Checked 2026-11-23.

## End of life

When Reddit refuses the account's requests, every fetch cycle fails. The fetcher logs PRAW's error, `last-run` stops advancing, and `/health` answers 503 once `last-run` is `STALE_AFTER_HOURS` old (7 by default), which the uptime check reports. The server keeps serving the last files written, so a feed reader shows no error: the feeds stop gaining items.

To retire the project:

1. Copy the Markdown archive out of the bucket if you want to keep it; the bucket goes with the GCP project.
2. In the private OpenTofu repository, destroy the Cloud Run stack and delete its GCP project, and remove the Cron Trigger that calls `POST /fetch` and the uptime check on `/health`.
3. Archive this GitHub repository, which stops CI, the weekly releases and Renovate, and delete the `reddit-rss-fetcher` package from the GitHub Container Registry.

## Versioning

Every push to main that changes the image publishes it as `latest` and
`sha-<commit>` and deploys it, by digest, to the Cloud Run service.
The `sha-*` images are the rollback window.

Releases are the git tags `vX.Y.Z` and their GitHub Releases, a changelog
of what main already deployed. They follow SemVer:
[auto-release](https://github.com/mbologna/auto-release) tags them from the
Conventional Commit types (`feat` minor; `fix`, `perf`, `revert` patch; a
breaking change major). A weekly CI run (Monday 06:00 UTC) tags the next
version when such a commit landed, or a maintenance patch when dependency
updates are waiting; a CVE fix releases on the push that brings it. A tag
builds no image. `version` in `pyproject.toml` is a placeholder and stays
`0.0.0`. See the
[versioning standard](https://github.com/mbologna/.github/blob/main/VERSIONING.md).

## Licence

MIT: see [LICENSE](LICENSE).
