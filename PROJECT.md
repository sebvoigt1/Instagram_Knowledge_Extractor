# IG Extractor: extraction rules

Every scheduled task and every manual run reads this file first. It defines how one saved Instagram post becomes one Notion library entry.

## Goal
Distil saved Instagram reels and posts into memorable advice. Each saved item becomes one entry in the Notion library. Main content types:
- **Action**: a concrete to-do can be derived.
- **Insight**: quotes, life advice, mental models to remember.

## Files in the project folder
| File | Purpose |
|---|---|
| `saved_items.json` | All saved items (from `parse_export.py`, later also from `inbox_add.py`). Fields: `code, kind (reel/p/tv), url, caption, creator, creator_name, saved_on, collections, ignored, life_area_hint, source` |
| `transcripts/<code>.json` | One per video: caption, transcript, language, duration, thumbnail file, saved_on |
| `work/` | yt-dlp info JSON + thumbnail per reel; `work/posts/<code>/` slides of photo posts |
| `batch_NN.json` | Codes of each batch of 50 |
| `done.txt` | Codes that already have a Notion entry (one per line) |
| `skipped.txt` | Codes that could not be downloaded (deleted/private), with reason; they get no entry |
| `inbox_log.txt`, `recheck_log.txt`, `review_log.txt` | One line per run of each scheduled task |
| `review_state.json` | State of the weekly review (see WEEKLY_REVIEW.md) |

## Collection → life area
Map your own Instagram collection names to life areas in `parse_export.py` (`COLLECTION_TO_AREA`) and list pure design/interior collections with `--ignore` (items only in those are skipped).
Life areas (Notion select): **Health, Food, Business, Mindset, Travel, Other**. Items without a collection: judge from content; Other if nothing fits.

## Field rules (exact Notion names; schema in NOTION_SETUP.md)
| Field | How to fill |
|---|---|
| Title | Short descriptive name (not the creator's clickbait hook) |
| No. | Running number. New entries get current max + 1 (one SQL `SELECT max("No.")` first). Never renumber. Always refer to entries by No. |
| Post URL | Item `url` |
| Format | Reel / Photo / Carousel |
| Creator | `@creator` (+ display name if useful) |
| Type | Action / Insight / Both / **Recommended** (a place, restaurant, hotel, product, tool to try) / **Invest** (any stock-pick or investment idea; never advice) / **Not useful** (engagement bait, pure promo, teaser hiding content behind a DM, duplicate) |
| Life area | See above |
| Synopsis | 2–3 sentences: what the post actually teaches |
| Key takeaway | One memorable line |
| Quote | Best line from the transcript if there is a genuinely good one (may stay in original language) |
| Action / Action type / Effort | Only for Action/Both: concrete next step; One-off or Habit; Quick / Medium / Large |
| Research | Only for flagged claims (see below) |
| Status | New; **Review** if flagged ⚠️ |
| Saved on | Item `saved_on` |
| Thumbnail | Image uploaded into Notion (see below) |
| Due date, In digest, Last shown, This week | Leave empty (set later by the user or the weekly task) |

## Writing rules
- Use transcript **and** caption together; the caption often carries the core message.
- Write in **professional English**, whatever the reel's language.
- **Never invent facts** that are not in the post.
- **Ignore engagement bait** ("comment X and I'll DM you", "follow for more", discount codes).
- **Dubious health or finance claims:** don't repeat them as advice. Start the warning sentence in the Synopsis with ⚠️, set the page icon to ⚠️, and run a quick web check. Fill **Research**: verdict first (`⚠️ Not substantiated.` / `⚠️ Partly.` / `✅ Substantiated.`), 1–3 sentences of findings, then `Sources: [title](url), …` (prefer primary sources: reviews, official bodies, journals). If the claim holds up, remove the ⚠️ from Synopsis and icon.
- Silent videos (no audio track): enter from caption + thumbnail, don't skip.
- Unavailable posts (deleted/private): no entry; log in `skipped.txt`.

## Photo posts
The image is the content; text fields are an index.
- Download slides: `.venv/bin/gallery-dl --cookies-from-browser safari -D work/posts/<code> -f "{num:>02}.{extension}" https://www.instagram.com/p/<code>/`
- Look at the slides, fill the normal fields; Synopsis says what the post shows and points to the slides.
- Page body: `## Slides` as a 3-column image grid in slide order (skip a pure "follow me" outro), then structured text only where it helps (e.g. a table of hotels or tools).
- If the image is only a title card and the content is in the caption: thumbnail only, caption content as a list/table.

## Thumbnails
Instagram image URLs expire within days: never store the link. Upload the image into Notion, either with `notion-create-attachment` (source_url = thumbnail_url, works while the URL is fresh) or `notion-create-file-upload` + `upload_files.py` for the local `work/<code>.jpg`. One upload can't be reused for two properties/blocks.

## Batches
50 items per batch (videos and photo posts mixed), newest saves first (`fetch_batch.py`). Review each batch in Notion before starting the next. After every entry, append its code to `done.txt`.

## Sort order and the Check formula
Library sorted by **No.**. The initial numbering followed Life area (Health, Food, Business, Mindset, Travel, Other) → Check (1 · OK, 2 · ⚠️ Flagged, 3 · Not useful) → Title A–Z; later entries are appended.
