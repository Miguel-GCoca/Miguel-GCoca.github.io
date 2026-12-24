# Miguel Grisales Coca — Portfolio Site

Personal portfolio for Miguel Grisales Coca, hosted on GitHub Pages at
`https://miguel-gcoca.github.io/`. Repo: `Miguel-GCoca/Miguel-GCoca.github.io`
(user-site repo, so Pages serves straight from `main`, no gh-pages branch needed).

Miguel is a Mechanical Engineering student at UCF (robotics/physical AI focus).
He's actively learning Jekyll/git/web dev through this project — when making
changes, prefer explaining the mechanism (which file, why) over just doing it
silently, and keep edits scoped to what was asked.

## Design taste

For any frontend/design work in this repo — layout, CSS, typography, color,
dark-mode handling, choosing a component/design-system approach, or a general
visual redesign pass — use the `taste-skill` skill installed at
`.claude/skills/taste-skill/SKILL.md`. It covers picking the right design
system for the kind of site this is, dark-mode token strategy, avoiding a
generic "AI slop" SaaS look, and other frontend taste conventions.

## Stack

- Jekyll (via the `github-pages` gem, so it matches GitHub's actual Pages build
  environment) + `remote_theme: artemsheludko/flexible-jekyll`.
- The theme is pulled in remotely (not vendored into the repo). We only keep
  **local override copies** of the specific theme files we've customized:
  - `_layouts/main.html` — sidebar (avatar, bio, nav, contact icons, footer).
    Also renders `_includes/construction-banner.html` near the top of
    `.content-box`, but only on individual project pages (`page.collection ==
    "projects"`) — not the homepage, about, resume, or posters as a whole.
    `index.html` separately renders the same include inside each project
    card's `.post-content`, under the excerpt. Both check the finished list
    against the project's slug, so a project's status only needs to change
    in one place. Shown on every project except the slugs listed in
    `_data/finished_projects.yml` — check that file for the current list
    rather than trusting a snapshot here. Update it as projects get
    finished; remove both includes entirely once nothing is left in
    progress.
    On project pages it also renders an empty `.page-toc` nav under the
    bio; `assets/js/page-toc.js` fills it from the page's `.section-header`
    boxes and `##` headings (first box becomes "Overview", other boxes use
    their bold text) and hides the bio, highlighting the section being
    read. Pages with fewer than 2 entries keep the bio.
    The sidebar has three headings on every page and screen size, all in
    the same style: "On this page" (when there's a TOC), "Site pages" over
    About/Projects/Resume/Posters, and "Contact me" (the theme hides that
    one at ≤768px; custom.css shows it again). The site links share the TOC
    list's styling (15px navy, grey track) and mark the current page with
    `aria-current`; project pages mark Projects (Miguel's call, 2026-12-24). New sections show
    up in the TOC automatically. Other pages opt in with `toc: true` in
    front matter (About, Posters); `toc-overview: false` (Posters) keeps
    the first box's own title instead of "Overview", and
    `data-toc-label="..."` on a `.section-header` div sets a short label (also works on `##` headings via a kramdown
    `{: data-toc-label="..."}` line, used for the capstone's 3 utilities).
    `data-toc-sub="..."` on an `.img-text-row` adds an indented sub-entry
    under the section above it, with no visible change to the page. Used
    where one header covers several topics (Catbot, ankle rig, exosuit,
    airfoil, worm, MUHASS, swept wing). ROAR has none on purpose: it
    already has 6 sections and subs would make the list too long. Catbot's
    and MMI's second header was "Project overview", which duplicated the
    first box's "Overview" entry, so they were renamed "Build and testing"
    and "System architecture" (2026-11-25).
  - `_includes/head.html` — `<head>`, meta tags, favicon (points at bio-photo.jpg
    instead of the theme's default icon). Viewport meta is
    `width=device-width, initial-scale=1` — deliberately no `maximum-scale`,
    since that previously blocked pinch-zoom on iOS. `custom.css` is linked
    with `?v={{ site.time | date: '%s' }}` (build timestamp) so each deploy
    gets a fresh stylesheet URL: GitHub Pages lets browsers cache CSS for 10
    minutes, and on 2026-11-05 that paired the new capstone page with a stale
    cached `custom.css`, so the overlays rendered as giant black shapes until
    a hard refresh. The description/og:description/twitter:description tags
    all use one `meta_description` value: `page.description`, else the
    page's `excerpt` (project pages only set `excerpt`), else
    `site.description`, HTML-stripped, with U+2060 word joiners removed,
    and escaped. Before 2026-11-05 they read only `page.description`, so
    every page had an empty meta description.
  - `index.html` — homepage template; loops over the `projects` collection
    instead of the theme's default blog-post loop
  Any other theme file (e.g. `_layouts/default.html`) is still coming straight
  from the remote theme — if we ever need to touch one, copy it in as a local
  override first (fetch from `github.com/artemsheludko/flexible-jekyll`)
  rather than editing it in place.

## Repo structure

- `_pages/about.md`, `_pages/resume.md` — standalone content pages.
- `_projects/*.md` — one file per project shown on the homepage. Front matter:
  `title`, `excerpt`, `order` (sort order on homepage — see the note above
  under "Open items" on how it's meant to be chronological), `completed`
  (plain "Month Year" string, rendered pinned to the bottom-right of the
  homepage tile via `.post-date` in `assets/css/custom.css`; omitted
  entirely for projects with no fixed completion date, e.g.
  `kinova-assistive-robotics` which is an ongoing lab position, and for
  `coming-soon`; `cpp-robotics-capstone` read `"In progress"` until it
  finished with 3 utilities, now `"November 2026"`), `img` (thumbnail path, relative to
  `assets/img/projects/`), `img-position` (CSS `background-position`
  for the thumbnail crop — supports percentages like `40% 50%` or edge-offset
  syntax like `left 20px top 10px`). Both `img` and `img-position` ship
  commented out as placeholders on projects that don't have a photo yet —
  uncomment once a file is added.
- `assets/img/projects/<project-slug>/` — one subfolder per project for its
  images (thumbnail + any inline body images). Folder name doesn't need to
  match the project's filename, but we've kept them matching by convention.
- `assets/video/` — video clips referenced from project bodies.
- `_scripts/capstone-overlays/` — `generate.py` + the C++ capstone program's
  CSV output. Regenerates the SVG layers in `_includes/capstone-overlays/`
  (inlined on top of every terminal screenshot on
  `_projects/cpp-robotics-capstone.md`). Miguel's calls (2026-11-05):
  - Every screenshot gets a top-right info box, white Lato Bold on a black
    box: for the PID runs, the transfer function with its parameters
    substituted (e.g. `G(s) = 16 / (s² + 2.4s + 16)`) and the gains; for
    the three IK runs (8-10, no overlay line), the robot's dimensions and
    target(s). The page says the boxes were added for it.
  - Highlights 2, 3, 4 and the robot joint (screenshot 7) get a
    full-resolution response line, Miguel's picks; Highlight 1 and the
    1st-order run (6) don't. The line is white, so each is shifted a few px
    (per-plot `offset`, chosen to need the fewest gaps: down for 3/4,
    left-and-down for 2, right for 7, since shifting down doesn't separate
    a slowly settling, near-vertical curve from its `*` marks) and a small
    gap is masked around any `*` still within 7 px, keeping every `*`
    visible. No peak/trough circles. The line's only label is "line added
    for visibility" (his exact wording), in the same boxed style, above the
    plot's axis header (under the plot on screenshot 7, where the info box
    takes that strip). "Hide overlay" hides the line and its label but not
    the info box.
  - The homepage tile image, `assets/img/projects/cpp-robotics-capstone/
    thumbnail.png`, is also generated (`build_thumbnail`): Highlight 4 with
    the same line baked into a PNG (tile images are CSS backgrounds, so an
    SVG can't sit on them), cropped to just the plot rows (his call: no
    axis header above, no program text below) and padded at the sides with
    the terminal background to 5:3.
  - The brief's Highlight 5 (1st-order numerical instability) was cut on
    purpose since "Not just second order" already shows a 1st-order plant;
    don't re-add it.
  Re-run the script rather than hand-editing the SVGs (it measures Lato
  Bold to fit each box); `--check` verifies the data curve (before the
  shift) passes within half a column of every ASCII `*`, that the gap
  positions match the real `*` marks, and that no box covers any terminal
  text (needs numpy + Pillow). Underscore folder, so Jekyll never
  publishes it.
- `assets/files/resume.pdf` / `resume.docx` — Miguel's resume, linked from
  `_pages/resume.md`. Replaced 2026-12-24 with his newest robotics resume
  (his pick):
  `~/local_projects/job_search/robotics/yadonai_mechatronics_research_engineer/Miguel_GCoca_Resume_12-23-26.{pdf,docx}`
  (before that, 2026-11-22, `mechanical/jpl_mechatronics_engineer/...11-13-26`),
  copied unchanged under the same filenames so no links change. To update
  it again, copy the newer file over these two; check first that it
  doesn't name the target employer (that one didn't).
- `assets/css/custom.css` — all our styling additions/overrides on top of the
  theme's `main.css`, linked from the local `_includes/head.html`. Reusable
  classes defined here:
  - `.site-nav ul` — strips bullets from the sidebar nav list.
  - `.resume-embed` — keeps the embedded resume PDF at its true (8.5:11)
    aspect ratio instead of a fixed pixel height, so it doesn't squish on
    mobile.
  - `.img-text-row` — floats media (an `<img>`/`<video>`, or an `.img-pair`/
    `.img-stack` group) to the left of the following text inside a project
    body; text wraps in the space beside it and drops to full width below
    once it runs past the media's bottom edge. All media is left-aligned —
    there is no right-aligned variant. Below a 900px *content-column* width
    (a CSS container query on `.content-box`, not a viewport media query —
    this reacts to the actual space available next to the sidebar, not the
    full page width), media unfloats and stacks above the text instead. That
    threshold is sized off the widest image on the site (500px) plus its
    margin plus a ~350px minimum text-column width, so no row's text column
    gets narrower than that while floating. Note: `@container` measures the
    *content box* (padding excluded) — `.content-box`'s own 280px of padding
    (260px reserved for the sidebar + 20px) caps its content width at
    `1250px wrapper max − 280px = 970px` even at full width, so this
    threshold must stay under ~970px or floating becomes unreachable on any
    screen size —
    raise/lower it in `assets/css/custom.css` to change that minimum. Below
    a 768px *viewport* width (an ordinary `@media` query this time, since at
    that point we're targeting actual phones rather than reacting to
    sidebar layout) media additionally drops to full column width — media
    author sizes like `style="width: 500px;"` are meant as desktop/tablet
    caps, not phone sizes, so this stage forces `width: 100% !important` on
    every image/video inside `.img-text-row`/`.img-pair`/`.img-stack` (the
    `!important` is required to beat those inline styles) and stacks
    `.img-pair` into a column instead of a row. `height` stays `auto`
    throughout so aspect ratios never break. This is also where
    `.content-box.content-box--article { display: block }` is
    re-asserted at doubled specificity, since the theme's own `main.css`
    re-declares `.content-box { display: flex }` inside its identical
    `@media (max-width: 768px)` block — without the specificity bump,
    article pages would fall back to flex layout on phones and every
    paragraph would shrink-wrap to its own text width instead of filling
    the column. Usage:
    ```html
    <div class="img-text-row" markdown="1">
    <img src="/assets/img/projects/<slug>/<file>.jpg" alt="..." style="width: 150px;">

    Text goes here, **markdown works** since of `markdown="1"` on the div.
    </div>
    ```
    Swap the `<img>` for a `<video autoplay loop muted playsinline style="width: ...px;"><source src="..." type="video/mp4"></video>` to embed a looping clip instead. Size is controlled per-element via inline
    `style="width: ...px"` (height is automatic — never set both, or the
    aspect ratio breaks). `markdown="1"` on the wrapping div is required for
    any Markdown syntax inside it (bold, links, `<br>`) to actually render
    instead of showing as literal text.
  - `.img-pair` — pairs with `.img-text-row` to show two images/videos side
    by side next to text (instead of just one). Wrap the pair in a div with
    this class and use that div as the media slot:
    ```html
    <div class="img-text-row" markdown="1">
    <div class="img-pair">
    <img src="/assets/img/projects/<slug>/<file1>.jpg" alt="..." style="width: 150px;">
    <img src="/assets/img/projects/<slug>/<file2>.jpg" alt="..." style="width: 150px;">
    </div>

    Text goes here.
    </div>
    ```
  - `.img-stack` — pairs with `.img-text-row` (or nests inside `.img-pair`)
    to stack two images/videos vertically instead of side by side. Same
    wrapping pattern as `.img-pair`, just stacked in a column.
  - `.content-box img/video/iframe { max-width: 100% }` — belt-and-braces
    mobile guard, separate from the breakpoint logic above. The theme
    already caps `<img>` at 100% width globally, but not `<video>` or
    `<iframe>`, so a clip authored at `style="width: 500px;"` could overflow
    a phone viewport outright; iOS Safari responds to that kind of overflow
    by shrink-to-fitting (zooming out) the *whole page*, which reads as
    "everything tiny and squished" rather than one broken element. This
    rule removes that failure mode regardless of where the media sits on
    the page.
  - `.construction-banner` — the amber notice box rendered by
    `_includes/construction-banner.html` (see `_layouts/main.html` above).
    Not meant to be used directly in page/project markdown.
  - `.content-box--article h2` / `ul` / `li` — gives Markdown `##` headings
    and bullet lists a styled look (PT Serif, navy accent, bottom-rule under
    h2) on article-type pages (`about.md`, `resume.md`, project bodies that
    use headings) — the theme has no styling at all for these, so without
    this they render as bare browser defaults. Project bodies mostly use
    `.section-header` instead of `##` headings, so this mainly affects
    `about.md` today. `h3`/`h4` got matching styles for the capstone page.
  - Added for `cpp-robotics-capstone` (reusable, each documented in a
    comment in `custom.css`): `.term-figure` (screenshot + inline SVG
    overlay, with a show/hide `.overlay-toggle` button wired up by a small
    script at the bottom of that page; also floats as the media slot of an
    `.img-text-row`), `.figure-pair` (two figures side by side, stacks
    below 760px container width), `.figure-trio` (three side by side, for
    the IK screenshots; stacks below 900px), `.term-figure__zoom` (the link
    wrapping each screenshot, opening the full-size PNG: terminal text is
    unreadable at phone width otherwise), `.term-block` (program output as text
    in terminal colors), `.eq-steps`/`.eq` (numbered steps with display
    equations; no MathJax on the site, equations are HTML + Unicode),
    `.course-cert` (small linked certificate thumbnail + text; wrap two in
    `.course-cert-pair` for side by side, text under each thumbnail), `.plot-figure`
    (wide light-background graph with caption, zoom link), and
    `.data-table` (opt-in clean table style replacing the theme's
    blue-gradient tables; wrap a Markdown table in
    `<div class="data-table" markdown="1">`).

## Analytics (GoatCounter)

Page views + outbound-link/download clicks are tracked with
[GoatCounter](https://www.goatcounter.com) (free for personal/non-commercial
sites, no cookie banner needed). Wired into `_includes/head.html`, gated on
`goatcounter-code` in `_config.yml` being non-blank so local dev builds don't
report views.

- **Setup Miguel still needs to do (I can't do this part — needs his email):**
  sign up at https://www.goatcounter.com/signup, pick a site code (e.g.
  `miguel-gcoca`), then put that code into `goatcounter-code:` in
  `_config.yml`. The dashboard lives at
  `https://<code>.goatcounter.com` and is login-only — only Miguel can see it.
- Pageviews are tracked automatically by the script. Clicks on outbound links
  (different hostname) and file downloads (`.pdf`/`.doc(x)`/`.ppt(x)`/`.zip`/
  `.mp4`) are additionally sent as custom events, prefixed `outbound:` /
  `download:` in the GoatCounter dashboard's page list, via the inline click
  handler in `head.html`.
- Time on page (added 2026-11-18): GoatCounter has no native duration
  metric, so `assets/js/goatcounter-time.js` (loaded from `head.html`
  inside the same gate) measures visible time and sends one event per page
  view, the first time the page is hidden, with the path
  `time:<pathname> <bucket>` (buckets `0-10s`, `10-30s`, `30s-1m`, `1-2m`,
  `2-5m`, `5-10m`, `10m+`). Filter the dashboard by `time:` to read it.
  Known trade-off: time after a visitor leaves the tab and comes back isn't
  added, to keep it one event per view. Because GoatCounter counts events
  in every widget, the dashboard's Totals widget should have "Exclude
  events" ticked (widget settings) or the site total roughly doubles.
- **Excluding Miguel's own visits from the stats:** GoatCounter's script has
  a built-in per-browser opt-out. Visit the site with `#toggle-goatcounter`
  appended to the URL (e.g. `https://miguel-gcoca.github.io/#toggle-goatcounter`)
  once on each of his own browsers/devices — it flips a `localStorage` flag
  that silently stops sending stats from that browser. Visiting the same URL
  again toggles it back on. This doesn't affect other visitors.

## Local dev workflow

- `bundle exec jekyll serve --host 127.0.0.1 --port 4444` runs the local
  preview at `http://localhost:4444`. WSL2 forwards localhost automatically,
  so it's reachable from the Windows browser with no extra setup.
- Auto-regeneration picks up changes to content/templates/CSS on save — just
  refresh the browser. **`_config.yml` changes require a full server
  restart** (kill it and re-run the serve command); the running process
  doesn't reload that file.
- Run `bundle exec jekyll serve` as a background/tracked process (Claude
  Code's `run_in_background`), not manually detached — it's gotten killed by
  session boundaries a couple of times and needed restarting.

### Known environment quirks (already patched, don't re-debug from scratch)

This WSL2 sandbox runs Ruby 3.2, but `github-pages` gem pins **Jekyll 3.9.0**
and **Liquid 4.0.3** (matching GitHub's actual production build environment,
which is on an older Ruby). Two of those old dependencies call Ruby APIs that
3.2 removed, and both were hand-patched directly in the local
`vendor/bundle/` install (which is gitignored — **never committed, and wiped
out by a fresh `bundle install`**, so if `vendor/` gets deleted/reinstalled
these crashes will come back):

1. `liquid-4.0.3/lib/liquid/variable.rb` — `taint_check` calls
   `obj.tainted?`, which Ruby 3.2 removed entirely. Patched to
   `obj.respond_to?(:tainted?) && obj.tainted?`.
2. `jekyll-3.9.0/lib/jekyll/utils/platforms.rb` — `proc_version` used an old
   `Pathutil#read` call incompatible with Ruby 3.2 keyword-arg handling,
   which crashed `jekyll serve`'s file-watcher specifically on WSL (because
   `/proc/version` contains "microsoft", triggering the `bash_on_windows?`
   codepath). Patched `proc_version` to just use `File.read("/proc/version")`
   directly.

If `bundle exec jekyll serve` starts throwing `NoMethodError: tainted?` or
`TypeError: no implicit conversion of Hash into Integer` again, reapply these
two patches rather than re-diagnosing from scratch. None of this affects the
real GitHub Pages build — it only matters for local preview in this sandbox.

Also: `webrick` is in the `Gemfile` explicitly — Ruby 3.0+ dropped it from
the standard library and `jekyll serve` needs it.

## Git / deploy workflow

- Git identity is configured globally: `Miguel Grisales Coca` /
  `mgrisalescoca@gmail.com`.
- Push auth is handled via `gh` (already authenticated as `Miguel-GCoca`) —
  its credential helper is wired into git, so `git push` just works, no
  token prompts.
- **Never commit or push without being asked explicitly** — Miguel has been
  iterating live against the local preview and often wants several rounds of
  changes reviewed before anything ships. Stage and show a diff summary,
  then wait for a go-ahead.
- Once pushed, GitHub rebuilds and republishes automatically — usually under
  a minute. `gh run list --repo Miguel-GCoca/Miguel-GCoca.github.io` or
  `gh api repos/Miguel-GCoca/Miguel-GCoca.github.io/pages/builds/latest`
  confirm build status if needed instead of just guessing/waiting.

## Bash completion (outside the repo, informational)

Set up in `~/.bashrc` (sources bash-completion) plus two files in
`~/.local/share/bash-completion/completions/`: `bundle` (subcommands +
`bundle exec <gem-executable>` completion by scanning `vendor/bundle`) and
`jekyll` (subcommands + per-subcommand flags). `bundle`'s completion
delegates to `jekyll`'s when it detects `bundle exec jekyll ...`. Not part of
the site itself, just quality-of-life for Miguel's shell.

## Open items as of last session

All projects now have real thumbnails and photos/video, including
`soft-bodied-worm` (`tiled_scale_body.jpg`, `full_assembly.jpg`). Every
`<img>` on the site has alt text.

Homepage `order` values are meant to be strict reverse-chronological by each
project's "Completed" date (2026-09-13 pass fixed a stale ordering and two
wrong years found along the way: `multimodal-sensing-system` was actually
completed September **2023**, not 2022, and `dynamic-swept-wing` April
**2025**, not 2024 — both corrected in the project body text too). Miguel
explicitly chose strict chronological over keeping the previous
publication-based promotion of `multimodal-sensing-system` into the top-4
row — don't reintroduce that promotion without asking him again.

The job-ready content/copy review of the projects + About page (MIT
CommLab's engineering portfolio guide as a structural reference) is
committed: typo fixes, the `dynamic-swept-wing` banner fix, the
"Technical Lead" section + 14-DOF stat on `bring-roar-to-life`, the Awards
section on `about.md`, and the bio + sidebar blurb (`_config.yml`
`about-author`) framing Miguel as a mechatronics generalist who names
ROS2, reinforcement learning and physical AI (his direction, 2026-08-27).

**Site-wide humanizer pass (2026-11-22, commit `2318719`, Miguel reviewed
the diffs himself):** every project page, About, the sidebar blurb and
the tile excerpts were rewritten with his humanizer skill
(`~/local_projects/job_search/.claude/skills/humanizer/SKILL.md`), so its house rules now
apply to new copy anywhere on the site, not just the capstone page: no
em/en dashes, no unneeded hyphens, no colon before a list, at most 2
clause commas per sentence, sentence case headings. Conventions that pass
set, keep them consistent on new pages:
- Header lines read `**<Course or project type>. Completed <Month Year>**`
  (period, not an em dash).
- Section headers name the topic, not the role (`**CAD design**`,
  `**Technical leadership**`, `**Systems integration**`); Miguel's call
  2026-11-25, replacing the old `Project role: **<Role>**. ...` headers.
  The role goes in the section's first bullet instead, e.g. `- As CAD
  Designer, I modeled ...` (or a lead sentence where the section starts
  with prose, like ROAR's control architecture).
- `**Project goals**` has no trailing colon.
- About's skill levels are `Skill (level)`; languages are `English
  (advanced speaking, writing and reading)`.
- Kept as-is on purpose: project titles (title case, they match the
  posters), paper/poster titles, proper names with hyphens (Chick-fil-A,
  T-LEARN, Wi-Fi, Joon-Hyuk), "4-bar", "co-authorship", and image alt text.
- Two logic quirks were flagged to Miguel and left unresolved (his call
  to revisit): the airfoil page's premise (friction lowers measured drag)
  vs. its result (downforce raised the drag reading), and the worm page
  calling speed "the main limitation" while saying it moved orders of
  magnitude faster than real worms.

**C++ robotics capstone page (`_projects/cpp-robotics-capstone.md`, added
2026-11-05 from a brief written in `~/git_repos/learn_cpp/capstone-website-brief/`,
then revised from that folder's `IMPROVEMENTS.md` the same day):**
finished with 3 utilities (IK, PID simulator, Kalman filter): Miguel cut
the planned 4th, a go to goal controller, on 2026-11-22 (scope change in
`~/git_repos/learn_cpp/capstone-website-brief/website-update.md`, which overrides
BRIEF.md/KALMAN.md on the utility count). Don't re-add it or a "Next
utility" roadmap entry. Tile reads `completed: "November 2026"` and the
slug is in `_data/finished_projects.yml` (no construction banner). The IK
screenshots (8-10) still show the old 5-item menu; recapturing them is a
capstone-side task, leave them unless Miguel asks. Placed second, right after "Bring
ROAR to Life", with `order: 1.5` (Miguel's call, 2026-11-05: ROAR stays the
first impression; a decimal avoids renumbering every other project). This
is a deliberate exception to the strict reverse-chronological ordering
below; don't "fix" it. The IK screenshots (8-10) are in, cropped from
the brief's copies (their title bar held a capture-script label), and the
capstone code is pushed (`b355eb9`). Every number on the page comes from the
brief or IMPROVEMENTS.md; don't round or change them. Deliberate
decisions, don't undo:
- **No C++17 mention**, Miguel's call (2026-11-05); keep it framed around
  the course. **ROS 2 is the exception**: since IMPROVEMENTS.md T1 (his
  direction) the intro, Tech details and tile excerpt say the capstone is
  *written in the style of* a ROS 2 package (package-style layout,
  namespaced includes, snake_case, ROS 2-style include guards). Never say
  it *is* a ROS 2 package or uses ROS features: no `package.xml`, no
  `ament_cmake`, no colcon, no nodes/topics. (Saying the Kalman code passes
  the ROS 2 style linters is fine; it's from KALMAN.md.) The include folder
  was renamed to `include/` on GitHub (`bc08885`) and Tech details says so.
- **Highlight 2's ζ/ωn show as "n/a" on purpose**, with a note: full PID
  makes that loop third order, so the program's second-order estimates
  (0.7017 / 8.6461, still visible in the screenshot) don't apply. The
  Before column and the robot joint's estimates are valid and stay.
- **Plain-Euler claim is "about 8% growth in 5 s"** (peak 1.042), not
  "would blow up".
- The ASCII plots have **26 rows**, not 25.
- **Voice:** the prose was rewritten on 2026-11-05 at Miguel's request with
  his humanizer skill (`~/local_projects/job_search/.claude/skills/humanizer/SKILL.md`;
  it lives in that repo, so it isn't auto-loaded here; read it directly).
  Its house rules apply to any new copy on this page: no em/en dashes, drop
  hyphens that aren't needed ("closed loop", "full resolution"; kept:
  3-DOF, Routh-Hurwitz, semi-implicit, the 10-90% range, repo names), no
  colon before a list, at most 2 clause commas per sentence, minimal bold,
  no bold-label bullet lists, no self-diminishing disclaimers. That pass
  rephrased the IMPROVEMENTS.md replacement sentences too; facts and
  numbers are unchanged, so don't restore the file's exact wording.
- **Utility 3 (Kalman filter), added 2026-11-06 from
  `~/git_repos/learn_cpp/capstone-website-brief/KALMAN.md`**, which overrides
  BRIEF.md where they conflict. Call it a Kalman filter tracking angle and
  speed (2 states), never "1D". It's a simulation, the program prints text
  only, and the 3 graphs (`kalman_*.png`, `.plot-figure`) were made from its
  CSV. The results table quotes the CSV run behind the graphs; screenshots
  11/12 are separate runs, so their numbers differ slightly on purpose (the
  page says so). Keep the "slight lag" and "near optimal, not exactly
  optimal" honesty points, and "about 5× / 90× / 660×" unsharpened. 11/12
  had their title bar cropped and a mouse cursor painted out; they have no
  info-box overlay since encoder, R and Q are already printed in the shot.
- The Coursera certificate (`certificate.jpg`, rendered from Miguel's PDF,
  completed 2026-11-03) sits at the top in a `.course-cert` block linking to
  the Coursera verify URL. Under it, a second block for *Intermediate C++
  Programming Techniques* (`certificate_intermediate.jpg`, completed
  2026-12-21, added 2026-12-24); it's also in About's Certifications
  section, which lists all 3 of his Coursera certificates (also ROS 2
  Foundations, Packt, 2026-09-24). PDFs in `~/Downloads/Certifications/`.
- Screenshot `7_robot_joint_pd.png` is cropped from the brief's copy (its
  terminal tab bar, rows 53-93, removed; 789 x 1013 px) and uses
  `.term-figure--narrow` so its text renders at the same size as the
  929 px shots.

**Cart pole and Unitree Go2 pages (`_projects/cart-pole-control.md`,
`_projects/unitree-go2-walking.md`, published 2026-12-24):** built from
briefs the training session wrote in `_briefs/<slug>/BRIEF.md` (not gitignored,
but never commit `_briefs/`: the repo is public and the briefs
hold private notes). Both are "In progress" with the construction banner,
`order` 1.2 and 1.3 (after ROAR, before the capstone). Miguel keeps the
rest of that Isaac Lab research private: no combined "Isaac Lab training"
page and no LLM written reward section on the site. Numbers come from the
briefs; don't round them. Each brief lists what the page must not claim
(no hardware results, the Go2 task and reward are Unitree's, no MuJoCo
walking yet) and open questions for Miguel (why he started, Claude Code
mention, whether a real Go2 is planned). Later news arrives as
`_briefs/<slug>/UPDATE-YYYY-MM-DD.md`, which overrides the brief: add a
progress log row and fix any number or status it changes.

**Needs Miguel's input/material before continuing:**
- **High priority (2026-09-02):** `anky-jr` (ankybot) project page needs a
  new section on failure mode evaluation and analysis. Miguel called this
  imperative to add soon — needs his write-up/content before it can go in.
- No project page yet for the Kinova Gen-3 / Assistive Robotics Lab work
  (his most recent lab position per `resume.pdf`, Sep 2025–Mar 2026) —
  needs his description + photos.
- Outcome numbers, if he has them: `human-augmentation-exosuit`
  (jump-height result), `mechatronic-musical-instrument` (volume
  reduction / MIDI latency), `multimodal-sensing-system` (validation
  accuracy vs. commercial devices, from the *Frontiers in Aging* paper),
  `dynamic-swept-wing` (what the PIV flow test actually showed).
- HAULC/MUHASS poster PDFs, if they exist — `_pages/posters.md` only has 2
  of the 4 posters that have text extracts sitting in `assets/files/`.

**Ready to do, just needs a go-ahead:**
- Compress video/image assets further, if page weight matters. The videos
  have already been shrunk: `assets/video/` was ~330MB and is 66MB across
  17 files as of 2026-11-22 (largest `catbot_walking_full_demo.mp4` 18MB;
  `training.mp4` went from 88MB to 11MB). The old large versions remain in
  git history.
- Move `multimodal-sensing-system`'s NIH/publication mention higher up
  its own page (still a closing "Research application" section). About's
  Publications entry already links to the project page.
