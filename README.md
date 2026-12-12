# Instagram_Knowledge_Extractor

Turns years of saved Instagram reels into a searchable, reviewed Notion knowledge base, and keeps it up to date automatically.
Built over about a week (5–12 Dec 2026) by the author working with Claude (Claude Code desktop app + Notion connector).

## What we built

**Outcome:** 495 saved Instagram items → **428 Notion entries** (74 design-only items ignored, 7 added later from the phone). Each entry has a title, synopsis, key takeaway, quote, concrete action, type, life area and thumbnail. 50 entries with dubious health or finance claims are flagged ⚠️ and carry a sourced research verdict.

**Pipeline**
1. **Export → item list.** The Instagram data export (JSON) is parsed into `saved_items.json` (`parse_export.py`). Items only in design/interior collections are ignored; collections map to life areas.
2. **Download + transcribe locally.** `fetch_batch.py` picks the next 50 items (newest first). Videos: `yt-dlp` (using the Safari Instagram login) + `faster-whisper` on the Mac (no cloud cost, ~20–40 s per reel). Photo posts: `gallery-dl` downloads all slides.
3. **Extract into Notion.** Claude reads transcript + caption (or the slides) and writes one entry per item, following the rules in `procedures/PROJECT.md`. Thumbnails are uploaded into Notion because Instagram image links expire.
4. **Verify claims.** Every flagged claim was checked twice against primary sources (studies via PubMed/NCBI, official bodies); links were tested; wrong or outdated verdicts were corrected.
5. **Organise.** Fixed running number **No.** (sorted by life area → check → title), a legend, counts per life area, and a "Check" formula (OK / Flagged / Not useful).

**Automation (Claude scheduled tasks, run while the Mac and the app are on; missed runs catch up on next launch)**
| Task | When | What |
|---|---|---|
| Reel Inbox | daily 20:30 | Turns reels shared from the iPhone (Share → Notion → Reel Inbox) into library entries |
| Weekly review | Mondays 07:00 | Refills the "📅 This week" batch (27 entries) and updates the progress line |
| Re-check finance | quarterly | Re-verifies investment, tax, law and price claims |
| Re-check links | every 6 months | Tests every source link in Research |
| Re-check health | yearly | Looks for newer meta-analyses and guideline changes |

**Making it usable (the "graveyard" problem).** 428 entries are too many to read at once. So the 218 core entries (Insight, Action, Both, Invest) are served in weekly batches of 27 (~5 a day, 8 weeks). For each one you choose one of four decisions: Reviewed, Scheduled, Habit formed (max 2–3 active) or Dismissed. Undecided entries roll over. The 94 "Not useful" entries have their own triage tab and counter. The 109 "Recommended" spots are reference only. Topic toggles on the page (e.g. "Business Content: Figuring out what I want") give a ranked reading path through related entries.

## What the author learned

- **Saving is not learning.** Hundreds of saved reels had never been revisited. Value only appeared once each one was turned into a takeaway plus a concrete action, and a weekly decision rhythm (review, schedule, make a habit, dismiss) was added.
- **Much of the feed is noise.** About 1 in 5 items had no lasting substance (engagement bait, "comment X for the DM", promos), and about 1 in 8 made health or finance claims that didn't hold up. Writing "Not useful" and ⚠️ explicitly is more honest than keeping everything.
- **Verify, then verify again.** The quick check during extraction missed things: the deeper pass corrected 15 verdicts, including one source that said the opposite of the claim. Primary sources beat search snippets, and evidence ages, hence the scheduled re-checks.
- **Test small before scaling.** 5 test reels, then photo-post tests, then batches of 50 with a spot-check after each. Rules (Recommended, Invest, skip deleted posts, photo-post layout) were settled on the tests, not mid-run.
- **Write the rules down once.** Every decision went into a procedure file (`PROJECT.md`, `INBOX_RUN.md` …). That is what lets unattended scheduled tasks behave like the interactive sessions, and what makes this handover possible.
- **Local beats cloud for the heavy part.** Free on-device transcription handled 370 videos; the only constraint was the old Python on macOS (pinned yt-dlp).
- **Capture must be one tap.** The iPhone share sheet into a Notion inbox removed the need to ever export again.
- **Tools have sharp edges.** A Notion schema change silently removed an ID column, and a view command wiped columns. Keep a local backup of anything you can't regenerate (here `entry_id_to_no.csv`), and check after every structural change.
- **A backlog needs a plan with a finish line.** A fixed weekly batch with a visible counter ("Week 1 of 8 · 0/218") turned an overwhelming list into something you can finish.
- **Curate by goal, not by category.** A ranked path for one question ("what is my next venture?") is more useful than a list filtered by life area.

## Rebuild it yourself

Requirements: macOS, Python 3.9+, Safari logged in to Instagram, the Claude desktop app (Claude Code) with the Notion connector, a Notion workspace. Budget: one evening for setup, then roughly 30–60 min of Claude time per batch of 50.

1. **Request your Instagram export:** Instagram → Settings → Accounts Centre → Your information and permissions → Download your information → *Saved* only, format **JSON**. Unzip it.
2. **Project folder:** create a folder, copy everything from `scripts/` and `procedures/` into it, then run `setup.command` (creates `.venv`, installs `requirements.txt`, transcribes 5 test reels listed in `test_batch.json`, a JSON list of 5 shortcodes you pick).
3. **Item list:** `python3 parse_export.py <export>/your_instagram_activity/saved --ignore "<your design collections>"`. Edit `COLLECTION_TO_AREA` in the script to your collection names first.
4. **Notion:** build the page, both databases and the views as in `NOTION_SETUP.md`. Replace the placeholders (`<WORKSPACE>`, `<PROJECT_FOLDER>`, `<…_DATA_SOURCE>`, `<…_VIEW>`, `<PROJECT_PAGE_ID>`) in `procedures/` and `scheduled_tasks/`.
5. **Test entries:** ask Claude in the project folder: *"Read PROJECT.md and create Notion entries for the 5 test transcripts."* Review and adjust the rules in PROJECT.md until you like the result.
6. **Batches:** `.venv/bin/python fetch_batch.py 1` (runs in the background, ~15–30 min), then *"Enter batch_01 into Notion following PROJECT.md"*. Spot-check, repeat with 2, 3, …
7. **Verification pass:** after all batches, ask Claude to verify every ⚠️ claim against primary sources and to test all Research links (see RECHECK.md for the format).
8. **Number + sort:** assign No. in your preferred order (e.g. life area → Check → title); keep a CSV backup.
9. **Scheduled tasks:** in the Claude app, create one scheduled task per file in `scheduled_tasks/` (the text after the front matter is the prompt):

   | File | Cron (local time) |
   |---|---|
   | `ig-extractor-reel-inbox.md` | `30 20 * * *` |
   | `ig-extractor-weekly-review.md` | `0 7 * * 1` |
   | `ig-extractor-recheck-quarterly-finance.md` | `0 19 3 3,6,9,12 *` |
   | `ig-extractor-recheck-halfyear-links.md` | `0 19 10 5,11 *` |
   | `ig-extractor-recheck-yearly-health.md` | `0 19 15 11 *` |

10. **Weekly review:** copy `review_state.example.json` to `review_state.json`, set `week1_start` (a Monday) and fill week 1 by hand or by running the weekly task once.

## Package contents
```
README.md                  this file: summary, learnings, rebuild steps
NOTION_SETUP.md            database schemas (DDL), views, page layout, connector pitfalls
review_state.example.json  state file for the weekly review
procedures/
  PROJECT.md               extraction rules (fields, types, flags, photo posts, thumbnails)
  INBOX_RUN.md             daily inbox procedure
  WEEKLY_REVIEW.md         Monday refill procedure
  RECHECK.md               periodic re-verification (3 scopes)
scheduled_tasks/           the five task prompts (placeholders instead of IDs)
scripts/
  setup.command            one-time setup + test transcription
  requirements.txt         pinned Python packages
  parse_export.py          Instagram export → saved_items.json
  fetch_batch.py           next batch: transcribe videos, download photo slides
  transcribe.py            yt-dlp + faster-whisper, resumable
  inbox_add.py             registers Reel Inbox links in saved_items.json
  upload_files.py          uploads local images into Notion file-upload slots
```
No personal data is included: no export, transcripts, Notion content, IDs or logs.

## Known limits
- Instagram downloads depend on a logged-in Safari session; when it expires, the daily task stops and says so in the "Last updated" line.
- Scheduled tasks only run while the Mac is on and the Claude app is open.
- The claim checks are careful but not professional advice; Invest entries are never investment recommendations.
- Not built yet: calendar integration for actions; a home-screen widget/digest for insights (fields `In digest`, `Last shown` are prepared).
