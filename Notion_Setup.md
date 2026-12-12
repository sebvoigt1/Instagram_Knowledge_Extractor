# NOTION SETUP

Build this once, by hand or by asking Claude (Notion connector) to run the statements below. Afterwards fill the placeholders in `procedures/` and `scheduled_tasks/` with your own IDs (Claude gets them with `notion-fetch` on the page/database).

| Placeholder | What it is |
|---|---|
| `<WORKSPACE>` | Name of the Notion workspace. Use a dedicated workspace and scope Claude's Notion connection to it |
| `<PROJECT_PAGE_ID>` | The "IG Extractor" page that holds everything below |
| `<LIBRARY_DATA_SOURCE>` | `collection://…` of the Saved Reels Library |
| `<INBOX_DATA_SOURCE>` | `collection://…` of the Reel Inbox |
| `<THIS_WEEK_VIEW>`, `<NOT_USEFUL_VIEW>` | `view://…` of the two views below |
| `<PROJECT_FOLDER>` | Absolute path of the local project folder |

## 1. Saved Reels Library (inline database on the project page)

Create the database with title property **Title**, then add the rest (DDL for `notion-update-data-source`):

```sql
ADD COLUMN "No." NUMBER COMMENT 'Running number; new entries get max + 1. Use it to refer to entries.';
ADD COLUMN "Post URL" URL;
ADD COLUMN "Format" SELECT('Reel':pink, 'Photo':blue, 'Carousel':purple);
ADD COLUMN "Creator" RICH_TEXT;
ADD COLUMN "Type" SELECT('Action':blue, 'Insight':purple, 'Both':green, 'Recommended':orange, 'Invest':yellow, 'Not useful':gray);
ADD COLUMN "Life area" SELECT('Health':green, 'Food':orange, 'Business':blue, 'Mindset':purple, 'Travel':yellow, 'Other':gray);
ADD COLUMN "Synopsis" RICH_TEXT COMMENT '2-3 sentence summary';
ADD COLUMN "Key takeaway" RICH_TEXT COMMENT 'One memorable line';
ADD COLUMN "Quote" RICH_TEXT COMMENT 'Best line from the reel, if any';
ADD COLUMN "Research" RICH_TEXT COMMENT 'Web check of flagged claims: verdict, short summary, source links';
ADD COLUMN "Action" RICH_TEXT COMMENT 'Concrete next step (Action/Both only)';
ADD COLUMN "Action type" SELECT('One-off':blue, 'Habit':purple);
ADD COLUMN "Effort" SELECT('Quick':green, 'Medium':yellow, 'Large':red);
ADD COLUMN "Status" STATUS('Review':red:to_do, 'New':gray:to_do, 'Review again':yellow:in_progress, 'Scheduled':blue:in_progress, 'Reviewed':green:complete, 'Habit formed':green:complete, 'Dismissed':brown:complete);
ADD COLUMN "Due date" DATE;
ADD COLUMN "Saved on" DATE;
ADD COLUMN "Thumbnail" FILES COMMENT 'Stored in Notion (Instagram image links expire)';
ADD COLUMN "In digest" CHECKBOX;
ADD COLUMN "Last shown" DATE;
ADD COLUMN "This week" CHECKBOX COMMENT 'In the current weekly review batch (set by the Monday task)';
ADD COLUMN "Added" CREATED_TIME
```
Set Status default = New.

**Check formula** (for sorting; add in the Notion UI as a formula property named `Check`):
```
if(prop("Type") == "Not useful", "3 · Not useful",
  if(or(contains(prop("Research"), "⚠"), contains(prop("Synopsis"), "⚠")), "2 · ⚠️ Flagged", "1 · OK"))
```
This is a reconstruction of the original formula; it gives the same three groups. Note: formula columns can't be queried with the connector's SQL, so the procedures check `Research`/`Synopsis` directly.

**Views** (tabs on the library; `notion-create-view` DSL):
- Default table: `SORT BY "No." ASC; SHOW "No.", "Title", "Status", "Type", "Life area", "Check", "Key takeaway", "Action", "Post URL"` (No. as first column)
- Actions board: `FILTER "Type" = "Action"` (and Both), `GROUP BY "Status"`
- Insights by life area: board grouped by Life area
- Gallery: cover = Thumbnail
- Not useful triage: `FILTER "Type" = "Not useful"; SORT BY "No." ASC; SHOW "No.", "Status", "Title", "Life area", "Synopsis", "Post URL"`
- (Optional) Digest: list, `FILTER "In digest" = true` (for a future widget)

## 2. Reel Inbox (full-page database under the project page)

For capturing new reels from the iPhone. Title property **Name**, then:
```sql
ADD COLUMN "URL" URL;
ADD COLUMN "Shared" CREATED_TIME;
ADD COLUMN "Inbox status" SELECT('New':gray, 'Processed':green, 'Duplicate':blue, 'Unavailable':red) COMMENT 'Set by the daily run. Leave empty when sharing.';
ADD COLUMN "Library No." NUMBER COMMENT 'No. of the created library entry';
ADD COLUMN "Note" RICH_TEXT
```
iPhone: Instagram → share icon → **Share to…** → Notion → choose Reel Inbox → Save. The daily task picks it up.

## 3. Project page layout (top to bottom)

1. Callout 🔄 **Last updated:** `<date>` · n new from inbox … (rewritten by the daily task)
2. One line describing the purpose
3. Toggle heading (H1) **🛠️ Instructions**: iPhone capture steps, initial setup, a **Legend** toggle (table explaining each field and value) and an **Entries per life area** toggle (count table: Entries, OK, ⚠️ Flagged, Not useful per life area + Total; refreshed by the daily task)
4. Toggle heading (H1) **📅 This week**: progress callout (week x of 8 · reviewed/total · Not useful triage x/94), one line explaining the four decisions, then a **linked view** of the library: `FILTER "This week" = true; SORT BY "No." ASC; SHOW "No.", "Status", "Title", "Life area", "Type", "Check", "Key takeaway", "Action", "Post URL"`
5. Optional topic toggles (e.g. a curated reading path through related entries)
6. Heading **📚 Library** + the Saved Reels Library database
7. The Reel Inbox database

## Pitfalls seen with the Notion connector
- `SHOW` in a view DSL **replaces** the whole column list; always list every column you want.
- Adding a property can make an existing auto-ID (`UNIQUE_ID`) column disappear, and re-creating one assigns **new** numbers in creation order. Keep any numbering you care about in a plain NUMBER column plus a local CSV backup.
- A linked view created with `parent_page_id` is appended at the end of the page; move it afterwards.
- `replace_content` deletes child databases unless you keep their exact `<database …>` tags; prefer targeted `update_content`.
- Rename and add in the same DDL call can fail; run them separately.
