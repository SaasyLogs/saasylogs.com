# saasylogs.com — marketing site

Project rules for the public site. The parent `CLAUDE.md` (how we work) still
applies, including branching and versioning — not restated here.

Product decisions, the parser, the backlog and anything unannounced live in the
private `SaasyLogs/App` repo. Not here.

## This repo is public

Everything committed here, including history, is visible to anyone.

- No keys, tokens, or credentials.
- No internal notes, and **no identifiers from a work org.** Class and method
  names from Randi's employer reached this site once and had to be scrubbed
  after the fact. Every code example on this page is invented or comes from a
  scrubbed fixture. Check before pushing.
- A mistake in history is public even after it's deleted.

## Root files are not optional

`favicon.ico`, `favicon.svg`, `apple-touch-icon.png` and `og-image.png` sit at
the **repo root**, duplicating what's in `brand/`. That duplication is
deliberate and matches DwelLogs.com.

Browsers, feed readers, link unfurlers and crawlers request `/favicon.ico` by
convention without ever parsing the `<link>` tags. GitHub Pages has no rewrite
rules — it serves the file at the path asked for or it serves nothing. For a
while these existed only under `brand/`, so every client that didn't read the
HTML got nothing.

`brand/` is the source of truth. The root copies are the endpoints the web
expects. **If you change an icon, update both** — and bump its `?v=`.

## How it's built

- Plain static HTML/CSS served by **GitHub Pages** from `main`. No build step
  until there's a reason for one.
- **Merging to `main` is publishing.** There is no separate deploy to think
  twice during.
- `styles.css` is a real stylesheet, not a `<style>` block — the page was 697
  lines before the CSS came out of it.
- The title font is self-hosted from `/fonts`. See `brand/README.md`; the short
  version is that the old stack named a font almost nobody has and silently
  fell back to Georgia.

## Domains

**`saasylogs.com` is canonical.** It's what the `CNAME` file holds (GitHub
Pages creates that file — don't delete it), what `<link rel="canonical">` and
the `og:` tags point at, and the only one GitHub serves.

Also owned, all forwarding at the registrar:

| Domain | Why |
|---|---|
| `sassylogs.com` | **The likely misspelling.** "Sassy" is the real English word; "Saasy" is the SaaS pun. People will type the correct English and be wrong. |
| `sassylog.com` | Both variations at once — misspelled and singular |
| `saasylog.com` | Correct spelling, singular |

**GitHub Pages serves exactly one custom domain per repo** (the apex plus its
`www`), so these cannot be added to `CNAME` or to Pages settings. They forward
at the registrar and that is the only place they exist.

When setting the forwards:

- **Turn off Link In Bio first.** Porkbun enables it on every newly registered
  `.com`, which auto-redirects the domain to `yourdomain-com.l.ink` and serves
  a Porkbun landing page. It holds the domain, so a URL forward configured
  underneath it does nothing. Symptom: the domain resolves, redirects, and
  lands on "A Brand New Domain! Brought to you by Porkbun."
- **Choose permanent (301).** Porkbun defaults to a temporary 302/307. Their
  reasoning is that it's reversible and doesn't affect the *target's* SEO,
  which is fine for a domain you might repoint — but these are permanent
  typo-catchers. A 302 leaves them eligible to be indexed as separate sites;
  a 301 consolidates everything onto `saasylogs.com`.
- **Never masked/frame forwarding.** It keeps the typo domain in the address
  bar and serves the site inside a frame, so link previews read the wrapper
  instead of the page and every share loses the `og-image.png` card.
- **Forward the path, not just the root**, so `sassylogs.com/anything` lands on
  `saasylogs.com/anything` rather than dumping everyone on the homepage.
- `www.saasylogs.com` needs no forward. GitHub redirects `www` to the apex
  automatically once the DNS records exist.

**Verify by loading them, not by trusting the settings screen.** All three
confirmed working 22 Sept, HTTP and HTTPS, with paths carried through.

`sassylogs.com` was broken for a while with **DNS pointing at GitHub Pages**
instead of a Porkbun URL forward: GitHub received the request, found no repo
whose `CNAME` contained `sassylogs.com`, and served its 404. HTTPS failed
outright because GitHub will not issue a certificate for a domain no Pages
site claims. Fixed by parking the domain and rebuilding the forward.

**A browser will lie to you about this.** After the fix, the page still showed
GitHub's 404 from a cached DNS entry. What settled it was querying DNS
directly — `https://dns.google/resolve?name=<domain>&type=A` in the address
bar — and comparing: a working forward answers `207.207.210.36/50/23`
(Porkbun), a broken one answers `185.199.x.x` (GitHub Pages). Check the IPs
before concluding a change did not take.

**A second domain can never be served by the `saasylogs.com` repo** — Pages
allows one custom domain per repo, so pointing DNS at GitHub can only ever
produce this 404. There is no configuration that rescues it.

This is the domain most worth fixing: "Sassy" is the real English word and the
one people will type.

### Never park saasylogs.com itself

The recipe below is for the three **typo** domains only. On 18 Oct
saasylogs.com was parked by mistake (the wrong row in Domain Management), and
the site went down: Porkbun swapped the GitHub records for its own
(`pixie.porkbun.com`) and Link In Bio redirected everything to
`saasylogs-com.l.ink`. Parking itself left TXT and MX alone, but both were
lost in the clean-up afterwards, which broke mail to support@ and removed the
record behind Google's domain verification, mid-OAuth-review. Check the domain
name on the Details page before clicking anything.

**The full record set, to restore saasylogs.com in one pass.** Turn Link In
Bio off first and delete any URL forward on it; then:

| Type | Host | Answer |
|---|---|---|
| A | *(blank)* | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (four records) |
| AAAA | *(blank)* | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` (four records) |
| CNAME | `www` | `saasylogs.github.io` |
| TXT | *(blank)* | `google-site-verification=AdLUkuk_d9Man1CNjwXvuUVNhLgjQOJr8n0CVtFhDc0` |
| TXT | *(blank)* | `v=spf1 include:_spf.porkbun.com ~all` |
| MX | *(blank)* | `fwd1.porkbun.com`, priority 10 |
| MX | *(blank)* | `fwd2.porkbun.com`, priority 20 |

The verification TXT is what proves the domain to Google for Search Console
and for OAuth branding; losing it can undo a verified consent screen. MX and
SPF carry the Porkbun email forward behind support@saasylogs.com. No `blog`
record: until it points at Hashnode, a `blog` CNAME to GitHub Pages is a
subdomain anyone's Pages site could claim.

Verify against Porkbun's own nameserver, not a public resolver, which can keep
an empty answer cached for a while:
`dig +short @curitiba.ns.porkbun.com saasylogs.com TXT` (and `MX`, `A`).

### The recipe that works

Typo domains only — see above. Porkbun, per domain. Two of the three were already set this way; the broken one
had DNS aimed at GitHub instead.

1. **Reset first if the domain has been fiddled with.** Domain Management →
   **Details** → Park Domain → **Park Now**. This removes ALIAS, CNAME, A and
   AAAA for the root, `www` and wildcard — the whole set that causes conflicts.
   Email is untouched; parking only affects web. A Porkbun landing page
   afterwards is success, not failure.
2. **Details → URL Forwarding → edit:**
   - Hostname: **blank** (root domain)
   - Forward Traffic To: `https://saasylogs.com`
   - Wildcard Forwarding: **on** — covers `www` and subdomains
   - Advanced → **301 Permanent** (Porkbun defaults to 302; see above)
   - Advanced → **Include the requested URI path**: on
3. Wait 10–15 minutes, then **load it in a browser** — both `http://` and
   `https://`. A forward that works on HTTP and fails on HTTPS means the
   certificate has not been issued yet.

A red conflict warning in the forwarding menu means leftover DNS records are
still present. Delete those, then re-submit the forward.

**No trailing slash in "Forward Traffic To".** Porkbun joins the target and
the requested path without checking for a slash between them, so a target of
`https://saasylogs.com/` turns `/see/` into `saasylogs.com//see/`. Harmless
(GitHub Pages serves it either way) but it is a second URL for the same page.
`sassylogs.com` and `saasylog.com` both had it until 5 Oct; fixed by entering
the target as `https://saasylogs.com`, and all three re-checked over http and
https with a path.

## Brand

`brand/README.md` is the source of truth: the mark, the violet palette with
measured contrast ratios, type, and what every file is for. Read it before
changing an icon — the sunglasses position in particular is a tested value,
not a taste call, and there's a note about judging it at 1:1.

**Cache-bust when an icon changes.** Every icon URL carries `?v=N`.

## Voice

- **Free. Not a free tier**, not a trial. There is no paid edition.
- Salesforce-specific, and says so. Don't hedge it into "log tooling".
- Lead with the path the code took, not with timings.
- **No invented numbers** — no user counts, no "X% faster", no savings claims.
  The product's argument is that tools hand you confident numbers they can't
  stand behind; the site cannot then do it.
- Promote what it does. Don't argue with feedback nobody gave.

## Visit counts

Decided 24 Nov: the site counts visits with GoatCounter (no cookies), so
tagged links (`utm_campaign`) show which posts bring people here, and the
Install buttons carry `data-goatcounter-click="install-marketplace"` to count
the step after. Until then the site had no analytics, on purpose: the
product's stance on customer data starts here.

- `count.js` at the root is GoatCounter's own script (ISC licence), copied so
  the page runs a pinned copy. To update it, replace the file from
  `https://gc.zgo.at/count.js`, read the diff, and bump `?v=` on every page.
- Every page gets the script line before `</body>`. A new page without it
  simply isn't counted.
- The add-on has no analytics. The Privacy section says the counting covers
  the website only; keep it that way.
- Visits from `localhost` aren't counted. To skip your own visits on the live
  site, open `https://saasylogs.com/#toggle-goatcounter` once per browser.

## Known gaps

- Protect `main` in repo Settings → Rules (free for public repos): require a
  PR, no direct pushes.
- The repo is still on the pre-`release/vN` branching model — see the migration
  note in `SaasyLogs/App/CLAUDE.md`.
