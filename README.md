# Construction Tracker – setup

## Files
| File | What it does |
|---|---|
| `00_reset.sql` | Removes the old tracker tables/functions (deletes tracker data, **not** login accounts). |
| `01_schema.sql` | Tables, rules (triggers), views, roles and security. |
| `02_seed.sql` | Project AV03, 5 trades, 18 items, 37 activities, 8 steps with default weights and predecessor links, 300 flats + 20 Lift Lobby locations. |
| `03_marble_quantities.sql` | Marble quantities from your take-off (1,208 flat-activity totals, 3,021.41 Sqm) and their 8,456 step rows. |
| `index.html`, `css/app.css`, `js/config.js`, `js/app.js` | The web app. Upload the whole folder to the host (Netlify / GitHub Pages) – keep the folder structure. |
| `manifest.webmanifest`, `sw.js`, `icons/` | Makes it installable (phone home screen / desktop) and reloads fresh after each deploy. Needs https (Netlify/GitHub Pages are). |

## Steps
1. Supabase → SQL Editor. Run, in this order, each file as a whole: `00_reset.sql`, `01_schema.sql`, `02_seed.sql`, `03_marble_quantities.sql`.
2. Authentication → Providers → Email. For testing, switch **Confirm email** off (otherwise new users must click a mail link).
3. Open the site (it must be served over http/https, not double-clicked, for install/offline to work). The first time it asks for the **Project URL** and the **publishable (anon) key** (Project Settings → API). Or type them into `js/config.js`. Never use the secret key.
4. Click **Create account**. The first account is the admin (if accounts already existed, the earliest one becomes admin).
5. Setup tab → give each person a role, then tick the trades they may edit (and **Approve** for engineers who may complete MIR / WIR).

## Rules enforced by the database (not just the screen)
- % between 0 and 100; any % above 0 needs a start date; 100% needs start and finish dates; finish not before start.
- Progress cannot decrease. At 100% the step locks.
- Predecessors (many per step): cannot start before a predecessor has started; start date not before the predecessor's start; % never above the predecessor's %; cannot finish before it finishes or date-wise earlier; a predecessor cannot be reduced below a successor that depends on it.
- Installed quantity is calculated (Total × %), so it can never exceed the total.
- Editors change only the trades they are assigned; only approvers complete MIR / WIR.
- Screen, bulk update, CSV import and any future mobile app all go through the same rules.

## Assumptions to check
- All signed-in users can **view** all trades; only assigned trades are editable.
- Default step weights: SPC 5, MEA 5, MDL 15, MIR 10, SIC 5, INS 50, WIR 10; Joinery with Assembly: 5, 5, 10, 5, ASS 30, 5, 30, 10. Editable in Setup.
- Installation depends only on **Site Ins Clearance and MIR**, as in your sheet.
- Locked (100%) rows still allow actual manhours, reference, issues and responsible edits. Admin can correct with a reason (logged).
- Undo of a bulk update is admin only.
- Planned manhours = rate per unit × total quantity; rates are blank until you enter them in Setup.
- Only marble quantities are loaded. Other trades have steps and links but no quantities until you import them (Import / Export → quantities).
- Tower A Level 02 copies Level 03 types; 3 locations have no apartment type.

## Notes
- Free plan: projects pause after about a week of inactivity and there are no automatic backups. Export the tracker CSV regularly, or move to Pro for backups.
- This was tested against a local PostgreSQL copy of the schema, not a live Supabase project. If anything shows an error, send me the message. If anything shows an error, send me the message.

## SQL run order (complete)
Fresh project: `00_reset`, `01_schema`, `02_seed`, `02b_marble_extra_activities`, `03_marble_quantities`, `04_fix_tower_b_flat12`, `05_a001_marble`, `06_av03_service_areas`, `07_bo2_marble`, `15_rename_stair_av03`, `08_rv49_marble`, `09_rv50_marble`, `10_rv53_marble`, `11_rv68_marble`, `12_av03_external_cladding`, `13_matrix_view`, `14_av03_joinery`, `22_joinery_av01_av02_rv68`, then `16_access_and_dates`, `17_activity_weights`, `18_progress_snapshots`, `19_admin_bulk_correction`, `20_matrix_dates`, `21_one_activity_per_bulk`, `23_matrix_indexes`, `24_statement_timeout`.
Existing project: just run the files you have not run yet (all are safe to re-run). `16_access_and_dates` is the latest.

## File 16: access, dates and limits
- New sign-ups are **unapproved**: they see only a waiting screen until an admin approves them (Setup → Users). Existing accounts stay approved.
- Per-user **Can view** per trade. Users with no trade ticked see no flat data. Admin sees everything. Editing or approving a trade implies viewing it.
- Actual start/finish dates cannot be after today (Asia/Dubai, setting `time_zone`).
- One bulk update is limited to `bulk_max_steps` rows (default 300, editable in Setup).
- `weekend_days` (default 0 = Sunday) drives the Working days column.
- `v_last_update` feeds the dashboard "Last update" card.

## Files 17 and 18
- `17_activity_weights`: activity weight inside an item (Item %) and the order of activities in the matrix (Setup).
- `18_progress_snapshots`: daily snapshots feeding the dashboard "Weekly progress" card. Takes the first snapshot when run, and schedules a nightly one at 00:00 Dubai if pg_cron can be enabled (Database -> Extensions). Otherwise an admin presses "Take snapshot now".

## Install as an app
- Phone (Chrome/Edge): open the site → menu → **Install app** / **Add to Home screen**. iPhone (Safari): Share → **Add to Home Screen**.
- Desktop (Chrome/Edge): install icon in the address bar.
- The app files are cached for opening when offline, but data and updates always need internet. After you deploy a new version, users get it on the next open (refresh once if they still see the old one).
- Database, SQL files and saved logins are unchanged by the rename, so nothing needs to be re-run.
