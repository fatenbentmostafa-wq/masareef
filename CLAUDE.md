# مصاريف البيت — instructions for Claude

The owner is Kareem ("الحج صاحب البيت"). Reply in **Egyptian Arabic**, short and friendly. He usually writes from his phone.

## What this repo is
- `index.html` — the whole app (single-file HTML/CSS/JS, RTL Arabic, dark emerald + gold theme). Firebase Auth + Firestore sync (project `masareef-elbeit`).
- `sw.js` — service worker. **Bump `const VERSION = "vNN"` on every deploy** or phones keep the old copy.
- `manifest.webmanifest`, icons — PWA bits.
- `firestore.rules` — server rules (mirror of the app's permission model). **Pushing a change to it publishes it automatically** via `.github/workflows/firebase-rules.yml` (needs repo secret `FIREBASE_SERVICE_ACCOUNT`, which Kareem adds himself — never ask for or handle the key). Check the run with `gh api repos/fatenbentmostafa-wq/masareef/commits/<sha>/check-runs` (job `deploy` of «Publish Firestore rules»). The service account has the IAM role «Firebase Rules Admin» (rules only, no data access); the workflow repairs a key mangled by phone copy/paste. Working since v76 (Dec 2026). Fallback: paste into the Firebase console.
- `android-app/` — Capacitor shell. The APK loads `https://fatenbentmostafa-wq.github.io/masareef/` (`server.url`), so **web changes reach the Android app without a new APK**. Only native-plugin changes need a new APK build.

## How to deploy (works from the phone — no laptop needed)
GitHub is linked to Kareem's Claude account and the Claude GitHub App is installed on this repo.
1. Attach the repo: `add_repo` owner `fatenbentmostafa-wq`, repo `masareef`, access `push`; then `git clone --depth 1 …`.
2. Edit `index.html`, bump `VERSION` in `sw.js`.
3. Syntax-check the inline scripts (extract `<script>` blocks without `src=` → `node --check`).
4. Commit and push straight to `main` (`git -c push.negotiate=true push origin HEAD:main`). End commit messages with the attribution lines the session gives you.
5. GitHub Pages deploys automatically. The sandbox can't open github.io, so verify with:
   `gh api repos/fatenbentmostafa-wq/masareef/commits/<sha>/check-runs` → `deploy` = `success`.
6. Tell Kareem to close the app fully and reopen it (twice if needed) to load the update.

Keep the previous version easy to restore (git history). For a big visual change he may say "try it, and if I don't like it we go back".

## How Kareem likes to work
- If he says **"رد عليا قبل ما تعمل حاجة"** or **"ورّيني الشكل الأول"**: explain / show a mockup screenshot first, don't change anything until he agrees.
- For UI work, show a real screenshot (Playwright, phone size 390px, dark theme) rather than describing it.
- Test before deploying: serve the folder with `python3 -m http.server`, open with Playwright, seed data into `localStorage["house-budget-v2"]` (`{months:{"YYYY-MM":{income,items:[{id,name,cost,paid,sec,cid}]}},commits:[…],savings:[…],owed:[…]}`), fake the clock with `page.clock.install(...)` when dates matter.

## Hard rules (he set these — never break them)
- Never type passwords, keys or tokens for him, and never create accounts. He does that himself.
- Don't control his computer. Don't touch his Desktop folder.
- Keystore / signing files stay private with him.
- The "secretly open users' camera/mic" feature was refused and stays refused. The allowed version: users capture/record themselves and send it to the admin.

## Key concepts in index.html (search these names)
- **Data**: `state.months["YYYY-MM"].items` (sections `basic` / `commit` / `external`, `cid` links an item to a commitment), `state.commits`, `state.savings`, `state.owed`. Every Firestore write goes through `schedule(key)` → `flush()`; `flushAll()` flushes pending ones.
- **Roles**: admin / editor / viewer; `myRole()`, `isAdmin()`, `canSee(p)`, `canEditP(p)`, `PERM_ROWS`; CSS classes `hide-X` / `ro-X`. Server rules mirror this in `firestore.rules`.
- **Preview as user** (admin only): `viewAs`, `enterPreview(email)`, `exitPreview()` — read-only; `schedule`/`flushAll`/`logEvent`/`recordLoc` are blocked while `viewAs` is set.
- **Current month follows payday**: `PAYDAY()` (default 26, admin sets it in Settings → يوم القبض, stored in `house.payday`), `nowKey()` returns next month from payday on.
- **Installments**: `paySchedule(c)` marks months paid from linked items, `pre` (paid before registering), `ahead` (money already paid covers more months) and `early` (total fully paid → the rest show «تم الدفع ✓»). `coveredIn(c,k)`, `stillDue(c,k)`, `commitStats(c)`. Current month is shown red/bold (`.pay .pm.now`).
- **Income & remaining** (الدخل / الباقي): admin only, always — `canSee("totals")` returns `isAdmin()`; months list and the PDF report check it too. The toggle is no longer in the permissions grid.
- **Owed money** («فلوس ليا برا»): never for editors — `EDITOR_NEVER` in `permOf()`; its grid cells are locked for editors. Viewers follow the grid.
- **Signed out → login page**: `#authGate` covers the app (`setGate()`, flag `house-budget-signedout` so it shows instantly on reopen) until username/password or Google sign-in.
- **Removed user → kicked out**: the house snapshot calls `kickOut()` when the doc is gone, my email left `house.emails`, or the listener gets `permission-denied` (also after the admin resets a password). It wipes this phone's house data, signs out, and shows the login page with a message.
- **Block a user** («🚪 خروج» next to each user, admin only): sets `house.blocked[email]=true`. That person's app shows «البرنامج قيد التحديثات» (`#blockScreen`, `setBlocked()`, flag `house-budget-blocked` so it shows instantly on reopen) and stays signed in; when the admin turns it off the screen goes away by itself. The owner can't be blocked.
- **Instant block/removal**: the house listener uses `includeMetadataChanges` and only lifts the «بيحمّل…» cover on a server-confirmed snapshot (cache could be stale). When an editor/viewer comes back to the app after >2.5s away, it covers the app and does `houseRef.get({source:"server"})` to re-check blocked/removed before showing anything.
- **No flash of hidden stuff on open**: `setBoot()` hides the app behind «بيحمّل…» (`html.booting`) on devices whose last user wasn't the admin (`house-budget-role` cache) and after any sign-in, until the house snapshot has run `applyRole()` + `applyHideRules()`.
- **Commitments per person**: always loop over `visCommits()` (not `state.commits`) in anything a person sees — pages, item dropdown, «add due», new month, PDF, alerts, phone reminders. Hidden ones come from `cmtHidden()` (`house.cview[role].ids` + name rules).
- **Commitment auto-hide** (🔒 in the users→الشهور والالتزامات grid): `cmtNameHidden(r,c)` = an item hidden by name on the month page whose name matches the commitment loosely (`looseName`: spaces, أ/ا, ة/ه, ى/ي, tashkeel ignored) OR an item linked to it (`cid`) that's hidden from that role — kept in `house.cvLink={editor:[ids],viewer:[ids]}` by the admin's `syncCvLink()` (runs inside `applyHideRules`).
- **«اللي اتصرف» (spent)**: admin + editors only (`canSee("spent")`), never viewers. Per editor, per month: admin adds transfers, editor fills what he paid for each basic item / commitment he can see and adds his own external expenses. Separate from the month's own figures; no carry-over between months. State `state.spent[month][email]={tr,pay,ext}`; server `houses/{id}/spent/{email}` = `{tr:{month:[…]}, rec:{month:{pay,ext}}}` — admin writes `tr`, editor writes only `rec` (see `firestore.rules`). Each item/commitment is an expandable card; the editor adds sub-items under it (`b.sub[key]=[{id,name,cost,date}]`, same row style as the month page), and «مصروفات خارجية» uses the same rows (`b.ext`). Paid per item = sum of its sub-items (`spPaid`; old single numbers in `b.pay` still count). `renderSpent()`, `spSave(part)`, `subscribeSpent()`. Writes use `set({part:{month:val}},{mergeFields:[FieldPath(part,month)]})` — NOT `update()`: on a missing doc the rules refuse update() as permission-denied (verified with the Firestore emulator, Dec 2026). Items hidden from the editor on the month page never show here: `spItemVisible(i,email)` = same rules as the month page (`priv.roles` incl. editor, or `priv.allow` incl. his email, and no «hide by name» rule via `hiddenRolesFor`). The admin can remove main items from an editor's page («🗑 شيل البند ده» inside an opened item; restore from «بنود شلتها»): **per month only** — stored as `hid:{month:["i:<item id>","c:<commitment id>"]}` on the editor's spent doc (an old flat list from v81–v85 is read as the current month), `state.spentHid[email][month]`, `spHid(email,month)`, `spHidMap()`; money already recorded under them still counts in the totals. The three groups (أساسية / التزامات / خارجية) are collapsible `details.sec` sections exactly like the month page (`spSec()`, open state in `spOpen` as `g:basic|g:commit|g:external`), with the items inside as expandable rows. Editors also get a bottom-bar button for it next to الالتزامات (`html.role-editor .tabbar [data-nav="spent"]`); the bar uses auto columns so hidden buttons leave no gaps.
- **📤 «في اللي اتصرف» toggle** (admin, basic items on the month page, `data-spt`, `spOn(i)`/`spDefault(i)`): `item.sp` true/false overrides the default (default = visible to editors on the month page). `sp:false` drops the item from editors' spent page; `sp:true` shows it even if it's hidden from them — since editors can't read private items, the admin's `flush()` runs `syncSpentExtras(mk,m)` which copies `{id,name,cost}` into each editor's spent doc as `extra:{month:[…]}` (`state.spentExtra`), merged in `spItemsFor()`. `copyItems` carries `sp` to new months. Also on «التزامات» rows: a linked item (`cid`) turns its commitment on/off on the editor's page (`spCommitDefault`, `spCommitFlags(k)` → `on/off/loose`), an unlinked one with `sp:true` shows as its own card (`spCommitItemsFor`); extras for these carry `sec:"commit"` (+`cid`).
- **«📤 إجمالي اللي اتبعت» card** (`#spSent`, top of «اللي اتصرف», admin + editor): sum of what's on that editor's page this month — basic items (`spItemsFor`, AMT) + commitments (`monthly`) + loose commit items, split أساسية / التزامات.
- **Bug fixed v89**: the month-data snapshot in `attachBackend` used to rebuild `state` without `spent/spentHid/spentExtra`, wiping «اللي اتصرف» to 0 on every sync. Any code that reassigns `state` must keep those three.
- **New month prefill**: `loadDraft(k)` for a month not saved yet (and the person can edit «المصاريف») starts from the last saved month before it via `copyItems(…,true)` + due commitments + income (`draft.from`, note in `#formNote`).
- **Users & permissions = one page** (`#tab-users`, admin only — non-admins are routed home): three sub-tabs (`setUpTab()`, `.up-tabs`/`.up-panel`): «الأشخاص» (add person, people list, «خروج إجباري لكل الأجهزة» moved here from home), «الصفحات» (`#permGrid`), «الشهور والالتزامات» (`#cvGrid`, `#mvGrid`). The old `#tab-access` page is empty; `access` links open users→الصفحات. The drawer has one entry (`#drAdmin`); Settings is personal stuff only.
- **Notifications**: only the bell at the top of home (no drawer item). Opening the page marks everything read (`nfOpened()` from `applyRoute`, `nfMarkAllRead()`); this visit still shows the «new» highlights (`nfQuiet` skips the re-render).
- **Startup**: every launch clears the URL hash (opens on home); editors are sent to «اللي اتصرف» once their role is known (`startedOn`). The screen stays on while the app is open (`keepAwake()`: native `KeepAwake` plugin if present, else `navigator.wakeLock`).
- **Home dashboard**: turned OFF in v90 at Kareem's request (`adm=false` in `renderDash()`); everyone gets the classic tiles. Code kept for easy restore: `renderDash()` (cards: month ring, sections, months trend, commitments, biggest items; each card has `data-go` to its page) + compact shortcut tiles `.grid6.mini`.
- **Saving a month** («إدخال», `#saveMonth`) opens the summary on that month.
- **App lock**: fingerprint / face / phone PIN. Native uses `@capgo/capacitor-native-biometric` with `allowedBiometryTypes:[3,4,5,7]` (7 = device PIN); web uses WebAuthn.
- **Hide amounts (👁 button)**: `HIDE`/`setHidden()` → `html.hide-money`; every amount shows the same «•••••» (`star()`), no hint of size. `maskInputs()` turns number boxes (income, item costs…) into read-only «•••••» text boxes (`data-masked`, real value in `data-real`); re-runs after every redraw (`renderAll` finally, wrapped `renderForm`, a MutationObserver, focusout) and re-hides a masked box whose value a redraw rewrote.
- **Location log** for non-admin users is coarse (`enableHighAccuracy:false`) — high accuracy made one phone's Wi-Fi drop.

## Also
- Claude artifact preview copy of the app: `https://claude.ai/artifact/Bgp6e8gMw94BNh1ZMRcr8c` (read it before republishing from a new conversation).
