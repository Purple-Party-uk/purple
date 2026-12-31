# Purple website

Static site built with Jekyll. GitHub Pages builds it for you: no software to install.

## Publish on GitHub Pages

1. Create a new repository on GitHub and upload everything in this folder (keep the folder structure; include the files starting with `_` and `.gitignore`).
2. In the repository go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. After a minute or two the site is live at the address shown on that page.
4. If the address is `https://USERNAME.github.io/REPO-NAME/`, open `_config.yml` and set `baseurl: "/REPO-NAME"`. If you use your own domain, leave `baseurl` empty and add the domain in Settings → Pages.

## Where things live

| To change… | Edit |
|---|---|
| Links for manifesto PDF, donations, join form, comment form, imprint | `_config.yml` |
| The policy areas | `_themes/*.md` (written by purple_admin; "Our vision" is the body, below the `---`, and is left off the page if empty) |
| A policy | `_policies/<area>/<policy>.md` (summary at the top, full text below the `---`) |
| A bill (Parts, clauses, schedules) | `_bills/*.md` (explanatory notes go below the `---`) |
| Agencies | `_agencies/*.md` (written by purple_admin) |
| Full policy papers | `_papers/<area>/<policy>.md` (written by purple_admin; each is replaced whole when its policy is published) |
| Pictures added in purple_admin | `assets/img/uploads/` |
| Speeches & Writing list | `_data/writing.yml` |
| Donation figures and donors over £1,000 | `_data/donations.yml` (set `example: false` once real) |
| Home page | purple_admin, Settings, Front page. It writes `_data/home.yml`; `index.html` says how each kind of section looks |
| About, Donate, Join, Privacy pages | `about.html`, `donate.html`, `join.html`, `privacy.html` |
| Colours, fonts, layout | `assets/css/style.css` |

### Add a policy
Copy an existing file in `_policies/`, give it a new `key`, set `theme` to the area's key (e.g. `money`), and list any bills by key. It appears automatically on the area page, the Policies page, search and any linked bill.

### Full policy papers
Upload the paper to `assets/papers/<policy-key>.pdf` and uncomment the `paper:` line at the top of the policy file. Until then the policy page says the paper is being prepared.

### Add a bill
Copy `_bills/tax-bill.md`, give it a new `key`, list the policies it delivers, and fill in `parts`. Clauses can be just a title, or a title plus `text:` once drafted.

### Photos and video
Put images in `assets/img/`. On a policy, uncomment `image:` / `video:` at the top of its file.

## Before launch
- Upload `assets/purple-manifesto.pdf` and `assets/purple-constitution.pdf`.
- Replace everything shown in pale lilac `[brackets]`.
- Privacy notice: legal review.
- Imprint in `_config.yml`: real name and address.
- Set `comment_form_endpoint`, `join_form_url` and `donate_url`. Until then those buttons show a "coming soon" message.

## Structure (Nov 2026 restructure)

Nav: The Plan · Policies · How we pay for it · News · About us · Donate · Join. The homepage is the vision.

| Content | File |
|---|---|
| Homepage promises and their tests | purple_admin, Timeline, The public Plan (it writes `_data/promises.yml`) |
| The Plan: stages, front-page timeline and what we introduce when | purple_admin, Timeline, The public Plan (it writes `_data/plan.yml`) |
| Status labels (Vision · Costed brief · Draft bill · Complete bill) | `_data/status.yml` |
| Cost tiers (Low / Medium / High) | `_data/cost_tiers.yml` |
| First Budget scorecard | `_data/budget.yml` |
| King's Speech text | purple_admin, Timeline, King's Speech for session 1 (it writes `_data/kings_speech.yml`) |
| How we pay for it: wording, sections and the policies in each | purple_admin, Settings, How we pay for it (it writes `_data/funding.yml`) |

Status is worked out automatically: "Draft bill" once any clause has text, "Costed brief" once the policy has `costing:`, otherwise "Vision". purple_admin writes `status: complete` on a bill marked Complete, which shows as "Complete bill". Set `status:` in a policy or bill to override.

Timing labels come from a fixed set tied to the Plan stages in `_data/plan.yml`. In a policy's front matter:

| Front matter | Label shown |
|---|---|
| (no `when:`) | TBC |
| `when: year1` | Year 1 |
| `when: years2-5` | Years 2–5 |
| `when: years6-10` | Years 6–10 |
| `when: beyond` | After Year 10 |
| `when: [year1, years2-5]` | Phased, Years 1–5 (spans stages: first stage, last stage) |
| `when: [years2-5, beyond]` | Phased, Year 2 onwards |

An unrecognised key shows TBC. The stages' `id`, `timing`, `from` and `to` are fixed, and purple_admin uses the same ones.
Every published bill is listed at `/bills/`. purple_admin writes `theme:` and `costs_money:` on it. Until the speech or the Budget has content, the site says it is being prepared.
The old `/first-year/` addresses redirect. Individual bill pages stay at `/bills/<key>/`.
