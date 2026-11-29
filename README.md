# JoãoGPT — automated AI news pipeline (Portuguese)

**A multi-stage Python pipeline that discovers AI news, scores it with an LLM, writes SEO articles in Brazilian Portuguese, and turns each article into ready-to-post content for 6 social platforms.** Powered the JoãoGPT site and newsletter.

> Status: built and run in production, then **paused**. The pipeline worked; the recurring cost of the paid scraping and news-discovery APIs (Reddit, X and similar sources) wasn't worth it before the brand had an audience. Kept as a reference build.

## What it does

```
DISCOVER ──► COLLECT ──► PROCESS ──► GENERATE ──► SOCIAL ──► PUBLISH
RSS, HN,      RSS feeds    Claude Haiku:  Claude Opus:   1 LLM call →    static site
GitHub AI                  summary +      full SEO        TikTok, Reels,  (Vercel) +
virality                   0–10 score     article PT-BR   carousel, X,    newsletter
score                      for BR readers                 LinkedIn,       (Beehiiv)
                                                          newsletter
```

1. **Discover:** pulls candidates from RSS (official AI company blogs), Hacker News and GitHub trending, and ranks them with a virality score (recency, source authority, AI relevance, engagement).
2. **Collect:** stores raw items in SQLite.
3. **Process:** a cheap, fast model (Claude Haiku) summarizes each item and scores its relevance for a Brazilian audience; low scores are rejected.
4. **Generate:** a stronger model (Claude Opus) writes a full SEO article in Portuguese, saved as Markdown with YAML front matter.
5. **Social:** one structured LLM call produces assets for 6 formats: TikTok script, Instagram Reel, carousel, X thread, LinkedIn post and newsletter blurb.
6. **Publish:** static website on Vercel, plus a serverless `/api/subscribe` endpoint that adds subscribers to Beehiiv server-side (API key never exposed to the browser).

Each article moves through explicit states in the database (`raw → processed / rejected → generated → social_done`), so any stage can be re-run on its own:

```bash
python automation/pipeline.py                                  # full pipeline
python automation/pipeline.py --etapas collect process         # only some stages
python automation/pipeline.py --etapas generate social --score 8
python automation/pipeline.py --dry-run
```

## Design choices

- **Model routing by cost:** the cheap model filters everything, and the expensive model only writes articles that passed the filter.
- **State machine in SQLite** instead of one long script, so failures are retried per stage and per article, with logs for every run.
- **Editorial rules as skills** (`skills/curation`, `skills/editorial`, `skills/distribution`): written guidelines the LLM follows, versioned in the repo.
- Optional AI thumbnails and reels via Higgsfield, and a WordPress publisher as an alternative output.

## Stack

Python · Anthropic API (Claude Haiku + Opus) · SQLite · feedparser · Vercel (static site + serverless function) · Beehiiv API

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env        # add ANTHROPIC_API_KEY (and BEEHIIV_API_KEY for the signup endpoint)
python automation/pipeline.py
```

See `QUICKSTART.md` for the 5-minute setup and `README_FINAL.md` for the full original documentation (Portuguese).

## How it was built

Designed and operated by João Prebelli; implemented with AI-assisted development (Claude).
