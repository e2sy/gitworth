# GitWorth — How much is your GitHub worth?

A playful, fully static GitHub profile "worth" calculator: enter any username,
get a dollar estimate from public stats. Dark warm copper theme, metal card
finishes, a top-100 leaderboard, shareable profile cards — everything in ONE
`index.html` file. No build step, no framework, no backend.

> A tribute to the original [GitWorth](https://my.gitworth.workers.dev) by Avinash.

## The formula

```
worth = $4,375                       (starting value)
      + $1,312.50 × √stars           (stars on the user's own public repos, forks excluded)
      + $700      × √contributions   (GitHub calendar, last 12 months)
      + $1,050    × √followers
      + $2,187.50 × years             (account age)
```

Each part is rounded to the nearest 25 cents; the total is shown in whole dollars.

## Files

| File        | Purpose                                                        |
| ----------- | -------------------------------------------------------------- |
| `index.html` | The entire site: styles, logic, seed leaderboard — self-contained |
| `404.html`  | GitHub Pages shim so pretty URLs like `/u/torvalds` work        |
| `README.md` | This file                                                       |

## Deploy to GitHub Pages (2 minutes)

1. Create a new public repository on GitHub (e.g. `gitworth`).
2. Upload `index.html` and `404.html` to the **root** of the `main` branch
   (drag-and-drop on github.com works fine, or `git push`).
3. Repository **Settings → Pages → Build and deployment**:
   Source = *Deploy from a branch*, Branch = `main` / `/ (root)` → **Save**.
4. Your site is live at `https://<username>.github.io/gitworth/`.

Profile pages are shareable as `https://…/#/u/torvalds`, and the `404.html`
shim also makes `/u/torvalds` style links redirect correctly.

## Personalize — edit `CONFIG` at the top of the `<script>` in `index.html`

Current preset: header/footer link to **github.com/e2sy** and **t.me/ExploitArc**.

| Key              | What it does                                                      |
| ---------------- | ----------------------------------------------------------------- |
| `ownerName`      | Footer credit: "Built by …" (empty → community credit)             |
| `ownerUrl`       | Header "GitHub" link + link on the credit name                     |
| `telegramUrl`    | Header "Telegram" link + link in the footer credit                 |
| `xHandle`        | Header "Follow @handle" link (empty → hidden)                      |
| `coffeeUrl`      | "Buy me a coffee" link (empty → hidden)                            |
| `githubToken`    | **Optional** — see warning below                                   |
| `apiBase`        | **Optional** — URL of your own API proxy (see rate limits below)   |
| `leaderboardRepo`| **Optional** — `'owner/repo'` for a shared leaderboard (see below)  |

## 3D animations

- **The 3D coin is a real button** — click it and it does a full coin flip
  (`rotateY 360°` in 970ms, Web Animations API). While a lookup is running it
  keeps flipping like the original's loading spinner.
- **Cursor tilt + glint** — hovering the coin makes it lean toward the pointer
  (up to 27°/35° with a .55s spring) while a shine sweep follows the cursor,
  masked to the coin's silhouette.
- **Floating** — the coin bobs and sways endlessly (7.5s loop) over a silk
  smoke backdrop that slowly "breathes" (18s zoom loop).
- **Finish recolor** — the Copper/Gold/Silver swatches recolor the coin AND
  the smoke live via CSS filter chains (`--metal`), like the original.
- **Equalizer button** — the header's animated bars toggle all motion.
- **Card tilt + glare** — the result card leans in 3D toward the cursor with a
  moving glare highlight (pointer devices only).

All motion respects `prefers-reduced-motion` and can be paused with the
equalizer button in the header.

## Rate limits — how lookups stay free

GitHub's API allows **60 requests/hour per IP** without a token. A lookup
needs 2–3 of those (user + repo pages), so a shared network can run dry.
This build fights that on four levels, and offers a fifth:

1. **Result cache** — each username's worth is cached in the visitor's
   browser for 24 hours; repeat lookups cost zero API calls.
2. **ETag conditional requests** — every GitHub response's ETag is stored;
   re-checking a profile sends `If-None-Match` and GitHub answers
   `304 Not Modified`, which does **not** count against the rate limit.
3. **Lean pagination** — repo pages are capped at 3 (300 repos) without a
   token, 10 with one.
4. **Stale-serve** — if the limit is hit, a previously calculated username
   still renders from cache with a "showing last calculated worth" notice
   instead of a dead error.
5. **Your own API proxy (the permanent fix)** — deploy the included
   Cloudflare Worker (`../gitworth-worker/`) and set `apiBase` in CONFIG.
   Then lookups leave the visitor's IP budget entirely: the Worker caches
   popular profiles at the edge and can hold a read-only token server-side
   (5,000 req/hour for everyone). See `gitworth-worker/README.md`.

## Tokens — read this before pasting anything

### 1. `githubToken` (optional, raises API limits)

Without a token, visitors use GitHub's public limit (60 requests/hour per IP,
plenty for a few lookups). A token raises it to 5,000/hour.

- Create a **fine-grained** personal access token:
  GitHub → Settings → Developer settings → Fine-grained tokens → Generate.
- **Public repositories (read-only)** access, **no** additional permissions.
- ⚠️ **Anything in `index.html` is public.** Every visitor can read the token.
  Never put a token with write access here. If in doubt, skip the token.

### 2. Shared leaderboard via `?admin=1` (optional, safe token usage)

A static site can't store everyone's lookups. This build solves it with your
own GitHub repo as the "database":

1. Create a small **public** repo (e.g. `gitworth-leaderboard`).
2. Create a **fine-grained** token with **Contents: Read and write** scoped to
   *only that repository* (Repository access → Only select repositories).
3. Open **your** deployed site as `https://…/?admin=1`, paste the repo
   (`owner/gitworth-leaderboard`) and the token in the bottom admin bar,
   click **Save locally**.
4. While you browse your site with that admin bar active, every successful
   lookup gets pushed to `leaderboard.json` in the repo. All visitors read
   that shared board automatically.

The admin token is stored **only in your browser's localStorage** — it is never
included in `index.html` and never sent anywhere except GitHub's API for your
one repo. Visitors without it just see the shared board and keep their own
lookups locally (marked with a dot on the board).

## Rebuilding / editing

The site is generated from maintainable sources (kept out of the repo):

- `scripts/gitworth/template.html` + `style.css` + `app.js` + `seed.json`
- Rebuild with `python3 scripts/gitworth/build.py` after editing any of them.

`seed.json` holds the featured top-100 board (usernames + worth). New lookups
merge over it automatically at runtime.

## Credits & disclaimer

Formula and concept inspired by the original GitWorth. Not affiliated with
GitHub. Just for fun — no sign-up, and lookups save only a username + score,
never who looked it up.
