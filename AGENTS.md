# AGENTS.md: reddit-rss-fetcher

Self-hosted Reddit RSS fetcher and subreddit archiver: authenticated feeds and Markdown exports behind a token-protected FastAPI proxy on Cloud Run. User-facing docs: `README.md`.

## Layout

- `src/reddit_rss_fetcher/__init__.py`: `main()` is the console script
  `reddit-rss-fetcher`, the image's command: `MODE=server` starts the
  server, anything else the fetcher.
- `src/reddit_rss_fetcher/fetcher.py`: the front-page feed and the
  subreddit archiver; console script `reddit-rss-fetch` (one cycle with
  `GCS_BUCKET`, a loop writing to `OUTPUT_DIR` without).
- `src/reddit_rss_fetcher/reading.py`: link posts' reading times: reads
  each linked page once, counts its article's words, and keeps the counts
  in `reading-times.json`; also the dots before a reading time.
- `src/reddit_rss_fetcher/text.py`: plain text and excerpts out of a post's
  HTML, a copy of feed-refinery's `text.py` rules so items read like its
  items: change both together.
- `src/reddit_rss_fetcher/server.py`: the FastAPI web service (feeds behind
  a token, `/health`, `POST /fetch`); console script `reddit-rss-server`,
  uvicorn on `$PORT` (Cloud Run sets it), default 8080. It reads
  `GCS_BUCKET` and `SERVE_TOKEN` at import.
- `tests/`: pytest; Reddit (PRAW) and GCS are mocked, and the `pages`
  fixture (`conftest.py`) serves linked pages: tests never touch the network.
- `Dockerfile`: two stages, `uv sync --locked` into `/opt/venv`, then a
  runtime without pip.
- `.github/workflows/ci.yml`: every image built on main is pushed and
  deployed to the Cloud Run service (`deploy_type: service`); the
  `auto-release` job tags the weekly changelog release.

## Conventions

- Conventional Commits, header at most 72 characters. The commit subjects
  that reach main are the changelog: `feat`/`fix`/`perf`/`revert` release, `refactor`,
  `test`, `docs`, `ci`, `chore` don't (a dependency update to runtime files
  goes into the weekly maintenance release). CI lints every commit with
  [commitlint-config-mbologna](https://github.com/mbologna/commitlint-config)
  and rejects `fixup!` commits; pull requests merge with a merge commit.
- Every push to main that changes the image publishes it as `latest` and
  `sha-<commit>` and deploys it, by digest, to the Cloud Run service: `main`
  is what runs on Cloud Run. Images carry no version.
- auto-release tags every Monday at 06:00 UTC, and cuts a maintenance
  release when only dependency updates landed. A push to main that fixes a
  CVE (a `fix(security)` commit, or a Dockerfile base image update that
  drops fixable HIGH or CRITICAL findings) is tagged at once. A tag deploys
  nothing.
- Coverage may not drop below `fail_under` in `pyproject.toml`; raise it
  when tests are added, through the template answer so the two stay equal:
  `uvx copier update --defaults --vcs-ref=:current: -d coverage_fail_under=N`.
- Dependencies: `uv add <pkg>`; uv.lock is committed and the image installs
  it with `--locked`. `exclude-newer` keeps releases younger than 7 days out.
- The pre-commit hooks run ruff, mypy and bandit in the project's
  environment (`uv run`): type stubs (`types-requests` and the like) go in
  the `dev` group, `uv add --dev <stubs>`.
- The image: non-root (uid 1000), no pip, nothing written outside `/tmp`
  or `/output` (local mode, a mounted volume).
- One program in the image is its `ENTRYPOINT`, and flags go in the
  container's arguments. With several programs the image has a default
  `CMD`, or none, and a deployment's command picks one.

## Versioning

Plain SemVer, per the
[versioning standard](https://github.com/mbologna/.github/blob/main/VERSIONING.md):
`vX.Y.Z` tags with a GitHub Release each, a changelog of what main already
deployed. A tag builds no image.

- Never create, move or delete tags, and never edit a version number to cut
  a release: auto-release tags from the commit types (`feat` minor; `fix`,
  `perf`, `revert` patch; `!` or a `BREAKING CHANGE:` footer major).
- Write Conventional Commit subjects; they decide the next version.
- `version` in `pyproject.toml` is a placeholder and stays `0.0.0`.

## Template

The skeleton comes from https://github.com/mbologna/python-app-template
(`.copier-answers.yml`). Renovate's copier manager opens a pull request
for each template release; resolve conflicts in favour of this project's
code. By hand: `uvx copier update`, then `uv lock` if dependencies changed.
To change an answer: `uvx copier update -d <question>=<value>`.

`README.md` and this file are the project's after the first copy, but keep
the template's skeleton: README's badges, then Development, Why not an
existing tool, Versioning and Licence; here Layout, Conventions, then the
project's own sections, Versioning and Template. The Versioning, Licence
and Template text matches what the template renders for these answers.
The template's `scripts/check-project-docs.py` compares them.
