# What is left to do

Status as of **26 Dec 2026** (sections 1–9 below were last reviewed on 23 Nov). Tick items off as they are done. Details for every item are in the guide named next to it.

## Where we left off (26 Dec) — analytics and Brevo call with the client

Done on the call and right after it:

- **Google Analytics 4**, under the client's Google account: account `Milica Uzelac`, property `milicauzelac.rs`, Measurement ID `G-GEGLF47F32`. You are Administrator.
- **Google Tag Manager**, under her account: container `GTM-KCK7N3VT`, entered in the panel and live since the 19:51 publish. Two tags (`GA4 – Google tag`, `GA4 – događaji sajta`), one trigger, four variables. Tested in Preview (`generate_lead`, `email_click`, `social_click` fired the event tag), then published. Live container is **version 3**: in the container's Settings, **Form interactions** and **File downloads** are off under automatic event detection, and **Allow user-provided data capabilities** is off (you switched them; not visible from outside).
- **Analytics settings:** six key events (`generate_lead`, `booking_request`, `booking_complete`, `workshop_signup`, `newsletter_signup`, `file_download`, no default value), three custom dimensions (`form_name`, `mesto`, `naziv_stavke`), retention 14 months, Form interactions and File downloads off under Enhanced measurement.
- **Brevo**, under her account, brought forward from "postponed": domain `milicauzelac.rs` authenticated (four DNS records in Netlify DNS: `brevo-code` TXT, two DKIM CNAMEs, `_dmarc` TXT), sender `kontakt@milicauzelac.rs`, list `Newsletter`, restricted API key (Transactional email: All; Contacts: write). Five variables in Netlify: `BREVO_API_KEY`, `MEJL_POSILJAOCA`, `MEJL_ZA_ODGOVOR`, `IME_POSILJAOCA`, `BREVO_LISTA_ID`.
- **Reply-to:** `kontakt@milicauzelac.rs` has no mailbox (the domain has no mail records), so the form function now sends replies to the address in `MEJL_ZA_ODGOVOR`, her Gmail (commit ff124d2). Tested live by you: the confirmation arrives from `kontakt@milicauzelac.rs` and Reply is addressed to her Gmail.
- **Consent, checked live from outside after the container was published:** a first-time visitor and a visitor who chose "Samo neophodni" get no request to Google and no Tag Manager script.

For the client: [docs/UPUTSTVO-ANALITIKA-I-NEWSLETTER.txt](docs/UPUTSTVO-ANALITIKA-I-NEWSLETTER.txt), a plain-text explanation in Serbian of what each tool is for and how she uses it (written 26 Dec, to send to her). Its Brevo campaign steps were written from knowledge, not clicked through.

**Session closed on 26 Dec, evening:** everything is pushed, the local folder equals GitHub. The only publish that day was yours from the panel at 19:51 (Tag Manager ID, with the reply-to change); the documentation commits are `[skip ci]`.

Still open from this session:

1. **Newsletter list check** — the client looks in Brevo (CRM → Contacts → Lists → `Newsletter`) for the address you signed up with from the site footer.
2. **Next day:** Analytics → Reports → Realtime shows a visit after cookies are accepted; a day later the Events page stops saying "No stream data detected".
3. **UTM links** for Instagram, LinkedIn and the newsletter go to the client (table at the bottom of [docs/03-analytics.md](docs/03-analytics.md)).
4. **Optional:** link Search Console in Analytics (Admin → Product links → Search Console links).
5. **Double opt-in template** in Brevo, before her first newsletter. Only she can make it (free plan, one user). Until then people who tick the newsletter box go straight onto the list. Its number goes into Netlify as `BREVO_DOI_SABLON_ID`.
6. **Brevo key:** it expires after 90 days without use, whatever expiry was chosen. If confirmations stop, check Netlify → Logs → Functions → `submission-created` first.
7. **Found while checking consent:** when a visitor first accepts and later switches to "Samo neophodni", Google stops loading but the two `_ga` cookies already set stay in the browser until they expire. Removing them on withdrawal is a small change in `src/layouts/Osnovni.astro` and needs one publish. Not done; your call.
8. A message sent to `kontakt@milicauzelac.rs` as a new e-mail (not a reply) bounces. A forwarding service on the domain would cover it; not needed for the site to work.

## Where we left off (17 Dec) — domain call with the client

Decided:

- **Hosting: Path A.** The site stays in your Netlify Pro team and you look after all future changes. No handover is planned.
- **Brevo and Cal.com are postponed** at the client's wish. Forms keep arriving through Netlify's e-mail notifications; the booking page keeps its request form; newsletter sign-ups only collect in Netlify under Forms.
- **Domains:** `milicauzelac.rs` (primary) and `milicauzelac.com` (alias that redirects to the `.rs`). Both are registered in the client's name at Loopia, and both use Netlify DNS: she replaced Loopia's nameservers with Netlify's (`dns1–4.p05.nsone.net` for `.rs`, `dns1–4.p08.nsone.net` for `.com`).

State on 17 Dec, evening — **the domain is connected and live:**

- `https://milicauzelac.rs` opens the site with a valid certificate. All four domains show Netlify DNS in Domain management.
- Pushed in one deploy (commit 0db33ac): `site_url` and `display_url` in `public/admin/config.yml`, the announcement bar link, and redirect rules in `netlify.toml`.
- **One address only.** `milicauzelac.com`, `www.milicauzelac.com`, `www.milicauzelac.rs` and `milica-uzelac.netlify.app` all redirect (301) to the same page on `milicauzelac.rs`, query string kept. Checked live after the deploy. Netlify does not redirect an alias or the `netlify.app` address by itself, and the `netlify.app` address cannot be switched off, hence the rules. Preview addresses (`deploy-preview-…--milica-uzelac.netlify.app`) are not redirected.
- Canonical link, share URL and sitemap now say `milicauzelac.rs` (they read Netlify's primary domain at build time).
- Panel sign-in works on `https://milicauzelac.rs/admin/` (you tested it). The old `netlify.app/admin/` address redirects there, so the client's bookmark still works; she signs in once more because the browser remembers the login per address.

Left for the domain:

1. ~~GitHub OAuth app "Milica Uzelac CMS": Homepage URL → `https://milicauzelac.rs`.~~ Done 17 Dec; the panel opens and signs in on the new address afterwards.
2. ~~One test message from the contact form on the new address.~~ Done 17 Dec, the message arrived. You also confirmed in your own browser that `.com` and `netlify.app` redirect to `.rs`.
3. Tell the client the new address and that the panel is at `https://milicauzelac.rs/admin/`.
4. ~~Guides for the client still print the `netlify.app` address.~~ Replaced 17 Dec in `docs/SPISAK-ZA-KLIJENTKINJU.md`; the "Current state" table in `docs/02-go-live.md` now describes the live site.

**The site is launched: Google indexing was switched on in the evening of 17 Dec.** Done the same evening: Search Console (domain verified, sitemap submitted, home page indexing requested), all forms tested on the new address, your e-mail off the form notifications, PageSpeed (100 in all four categories), and the 22 Dec workshop moved to `/rad-sa-mnom/grupne-radionice/od-zelje-do-realizacije-ispuni-svoj-najveci-cilj/` (the old address `/granice-bez-grize-savesti/` redirects; rule in `netlify.toml`). Next: Google Analytics and Tag Manager under the client's Google account, planned for 18 or 19 Dec; the step-by-step is [docs/03-analytics.md](docs/03-analytics.md), Parts A–F (rewritten 17 Dec). In a few days, check that Google has picked up the site (`site:milicauzelac.rs`, or Pages in Search Console; the sitemap should show 28 discovered pages). **Icons stay as they are** (browser tab icon, phone icons, fallback sharing image with the old mark): the client is happy with them and did not ask for a change; an MU-initials version went live by mistake for a few minutes on 17 Dec and was taken back (commits a1ce18e, 1899ecc). Change them only if she asks. The privacy policy placeholders and the consent for testimonials are with the client. Brevo and Cal.com stay postponed until you bring them up.

**Session closed on 17 Dec, late evening:** everything is pushed, the local folder equals GitHub, and nothing is waiting to be published. Two publishes that evening after the domain one: the workshop address (with the icon change that was taken back by the second). Live check at closing: site, panel, sitemap and the three redirects answer correctly; pages say `index, follow`; the original icons are live; the Search Console TXT record is visible in DNS.

## Where we left off (13 Dec)

Two batches of changes from the client, published on 13 Dec in one deploy (commit 071a5ce). She has not seen them yet; expect a round of feedback.

- **Početna:** hero portrait sharper and larger, same gap to the text as to the screen edge; light-blue shape lower and more visible (moved once more the same evening to match her drawing: about 93 px left of and 61 px below the portrait on her screen); leaf and squiggle removed.
- **Utisci:** every testimonial justified, new ones too.
- **O meni:** story photo fills its column (it can be taller than a low laptop screen; she drew it that way).
- **Moja misija:** intro sentence on one line; quote 56rem wide; Vizija text justified.
- **Individualne sesije:** round photo on the right that follows the text (panel: Stranice → Individualne sesije → Vrh stranice → Fotografija). **Placeholder illustration until she uploads a photo.**
- **Grupne radionice:** photo fills its column, up to the text. **The photo spot is hidden while the panel field is empty** (her wish, evening of 13 Dec) and appears by itself when she uploads a photo: Stranice → Grupne radionice (pregled) → Vrh stranice → Fotografija.
- **Rad sa mnom:** oval slot for a landscape photo (panel: Stranice → Rad sa mnom (pregled) → Vrh stranice → Fotografija). **Hidden while the field is empty**, appears by itself when she uploads a photo.
- **Logo:** her MU initials only, no white circle, as a vector (`src/assets/brend/logo-mu.svg`, traced from the 500 px PNG she sent, `logo-mu.png`; the handwritten name across the letters and the English tagline are removed). Same width in the header as the old circle. The browser tab icon and the sharing image still use the old mark, and stay that way unless she asks (decided 17 Dec).
- **Footer:** logo, menu and contact stand in one row from 1056 px up (was 960): her longer e-mail address made the page scroll sideways at 960–1010 px.
- **Text, all pages:** every Enter in a panel text field starts a new paragraph; `**word**` makes bold in the regular page texts; blog posts justified.
- **Whole-site justified text, on trial:** switch in the panel, Podešavanja → Opšta podešavanja → Izgled teksta. Applies from tablet width up; phones stay left-aligned. Narrow columns (testimonial cards, Vrednosti) show gaps between words because browsers do not hyphenate Serbian.

How she sends changes now: an e-mail with numbered items and a screenshot per number, pasted here as is.

Still open, checked in the repository on 13 Dec:

- Done since 9 Dec: contact e-mail, Instagram, LinkedIn and TikTok links, the "Kada ne radim…" photo.
- Phone is empty (fine if she does not want one shown).
- Privacy policy placeholders and the lawyer review.
- The 22 Dec workshop still has the old address `/granice-bez-grize-savesti/`.
- Testimonials: confirm each person's consent.
- Booking calendar link and GTM ID are empty; Brevo not confirmed.
- **Domain** (section 4) and the **hosting path decision** (section 6) are still the next big step.

## Where we left off (9 Dec)

The client has put in most of her content: workshops (one open for 22 Dec, six held), nine blog posts, four testimonials with real names, her story and mission texts, the announcement bar, and 23 photos. She publishes by herself with **Publish Changes**.

Design changes made and published on 9 Dec (three deploys, 45 credits):

- **Moja misija:** the quote is in Jost, regular, upright; justified from tablet width up, centered on phones.
- **O meni:** education list hidden by a switch (panel: Stranice → O meni → Obrazovanje i iskustvo → Prikaži na stranici); story photo 30% bigger, top left, follows the text; text justified; blue circle and leaf removed; handwritten line on one row.
- **Individualne sesije:** intro in paragraphs and justified; "Cena" removed from Praktične informacije.
- **Grupne radionice:** intro in paragraphs and justified; photo slot on the right that follows the text (panel: Stranice → Grupne radionice (pregled) → Vrh stranice → Fotografija). **Shows a placeholder illustration on the live site until she uploads a photo.**
- **Utisci:** testimonial text in Jost; the large one justified.
- **All pages:** the intro text respects paragraphs from the panel; photos wider than their frame load at a sharp size.

Still open, checked in the repository on 9 Dec:

- Contact e-mail is still `kontakt@tvojdomen.rs` (visible on the live site); phone empty; social links generic.
- Intro call length and price still "Upiši…" (Zakazivanje page).
- Privacy policy placeholders and the lawyer review.
- The 22 Dec workshop still has the old address `/granice-bez-grize-savesti/`; rename before Google indexing is switched on.
- Testimonials: confirm each person's consent.
- "Kada ne radim…" on O meni has no photo yet.
- Booking calendar link and GTM ID are empty; Brevo not confirmed.
- **Domain** (section 4) and the **hosting path decision** (section 6) are the next big step.

**Where things stand:** the site is built, live as a preview at **https://milica-uzelac.netlify.app**, stored in the **public** GitHub repository `zerotoonebros/milica-uzelac-sajt`, and publishes automatically on every push. It is hidden from Google. All content is draft. The client can sign in to the editing panel and publish on her own.

## Where we left off (20 Nov) — after the call with the client

Done on the call:

- **Client has a GitHub account** (`MilicaUz12`) and is a collaborator on the repository.
- **Client signed in to the editing panel** at `/admin/` and edited the home page.
- **Her first publish was blocked by Netlify** ("Unrecognized Git contributor"): on the Free plan, a private repository only builds commits from members of the Netlify team.
- **Fix: the repository is now public**, and it was linked to the Netlify project again so Netlify picked up the change. Before the switch the whole history was scanned for keys and tokens; none were found.
- **Confirmed:** her next edit (18:49, **Save and Publish**) went live by itself, with no help from you.

Consequences of the public repository:

- Anyone can read the code, the draft texts, these guides and the commit history. Never commit keys or passwords; they belong in Netlify's environment variables.
- The commit history shows the e-mail addresses of both of you. The client can hide hers for future commits in GitHub under Settings → Emails → "Keep my email addresses private".
- After the handover the repository must **stay public** (or the client pays for Netlify Pro), otherwise your commits would be the blocked ones.

Done after the call (confirmed by you, 23 Nov): the client tried editing on her own again and it worked. The four follow-ups from the call are closed:

- **Plain Save test** — done.
- **Photo upload** through the panel — done.
- **Announcement bar** — agreed with the client. Note: as of 23 Nov the repository still holds the example text ("Granice bez griže savesti"); whatever she chose has not been published yet, so check the live site before launch.
- **Design feedback / content** — moved to sections 2 and 3 below; the ball is with the client.

Nothing new has been pushed to GitHub since 20 Nov, so none of her later tests created commits.

**Also done on 23 Nov, on our side:** form notifications (yours and the client's), all five forms tested live, Netlify Pro plan, badge decided, design accepted by both of you, all topic chips on the home page apricot, panel language settled, two hosting paths written up, Serbian to-do list for the client written.

**Next step: a call with the client.** Before it, send her [docs/SPISAK-ZA-KLIJENTKINJU.md](docs/SPISAK-ZA-KLIJENTKINJU.md) and ask her to register the domain and decide the hosting path. On the call: domain → Brevo → Cal.com → legal placeholders; Google Analytics on a second call once the domain is live. Everything left in sections 3–7 waits on her.

## Picking up tomorrow

```bash
git pull
npm run dev
```

Then open http://localhost:4321. Always run `git pull` first now: the client edits through the panel, and each of her edits is a commit.

Remember: **every `git push` and every Save and Publish in the panel publishes the site and costs 15 Netlify credits.** Since 23 Nov the team is on Netlify's **Pro plan**: 3,000 credits a month for $20, billing period from the 23rd to the 22nd, so about 200 publishes a month shared with your own site. Usage is under the team's Usage & billing. Put `[skip ci]` in a commit message to push without publishing.

---

## 1. Finish the hosting setup — you, in the browser

Guide: [docs/02-go-live.md](docs/02-go-live.md)

- [x] **Client login for the editing panel** — done 19 Nov. GitHub OAuth app "Milica Uzelac CMS" registered under `zerotoonebros`, keys installed in Netlify.
- [x] **Test the editing panel end to end** — done 19 Nov. Signed in at `/admin/`, changed one word on the home page with **Save and Publish**, and it appeared on the live site.
- [x] **Publish button for the panel** — done 27 Nov (Step 5). Skipping it bit us: the client saved a day of work with **Save**, clicked **Publish Changes**, and nothing deployed. The button now starts a deploy through `.github/workflows/objava-iz-panela.yml` and a Netlify build hook kept in the GitHub secret `NETLIFY_BUILD_HOOK`; nothing to set up per browser.
- [x] **Form e-mail notifications** — done 23 Nov. Netlify → **Forms** → **Submission notifications** tab (not Project configuration → Notifications, which lists only deploy events). Two e-mail notifications, "Any form": yours and the client's; hers confirmed.
- [x] **Test all five forms on the live site** — done 23 Nov by you and the client: contact, newsletter, workshop sign-up, program inquiry and booking request all appear in Netlify under Forms and the notification e-mails arrive.
- [x] **"Powered by Netlify" badge** — decided 23 Nov (Project configuration → General → Powered by Netlify badge).
- [x] **Let the client try editing** — done 20 Nov. She signed in, edited the home page and published by herself (after the repository was made public).
- [x] **Credits** — read on 23 Nov: Pro plan, **3,000 credits a month** ($20), billing period runs from the 23rd to the 22nd. At 15 credits a publish that is about 200 publishes a month, shared with your own site. Form submissions cost nothing.
- [x] **Check the site on real phones** — done by you and the client, 23 Nov; looks fine.

## 2. Design review — you, then the client

Live style guide: https://milica-uzelac.netlify.app/stil/ · Notes: [docs/01-design-system.md](docs/01-design-system.md)

- [x] **Palette** — accepted by you and the client, 23 Nov. Changes later only if needed.
- [x] **Fonts** — accepted, 23 Nov (EB Garamond, Jost, Ms Madi).
- [x] **Logo** — accepted for now, 23 Nov. If the client ever brings her own, it replaces the files in `public/brend/` and the header.
- [x] **Go through every page** — done by you and the client, 23 Nov, on desktop and phone. One change requested: on the home page, every topic chip in "Sa čim ti mogu pomoći" gets the apricot background (previously every fourth one). Done in `src/pages/index.astro`; new chips added in the panel look the same automatically.
- [x] **Client's feedback** — she is happy with the look (23 Nov). Future tweaks as they come up.
- [x] **Panel language** — stays as it is (23 Nov): Sveltia's own buttons in English, every field name in Serbian. The client already edits and publishes with it, and the handbook says so.

## 3. Content from the client

Everything on the site now is a draft I wrote. Full table: [docs/05-launch-checklist.md](docs/05-launch-checklist.md). **Client-facing version in Serbian, ready to send: [docs/SPISAK-ZA-KLIJENTKINJU.md](docs/SPISAK-ZA-KLIJENTKINJU.md)** (written 23 Nov) — she does all of this herself in the panel; only the decisions in its section 1 come back to you.

- [ ] **Photos** — every photo slot shows a placeholder illustration. Portrait (4:5) for the home page and "O meni"; square for two sections; landscape for blog, workshops, programs.
- [ ] **Alt text** for every photo (one sentence describing it).
- [x] **Contact details** — her e-mail and location are in (checked 17 Dec). Phone is empty; fine if she does not want one shown.
- [x] **Social media links** — Instagram, LinkedIn and TikTok are hers (checked 17 Dec).
- [ ] **Biography** — "O meni" and "Moja priča".
- [ ] **Education and certificates** — three "Ovde upiši…" placeholders. The section is switched off in the panel, so they are not visible (checked 17 Dec); fill them in before switching it on.
- [ ] **Mission, values, vision** — "Moja misija" page.
- [x] **Individual sessions** — no "Upiši…" placeholders left (checked 17 Dec); "Cena" was removed at her wish.
- [x] **Intro call** — no placeholders left on the booking page (checked 17 Dec).
- [x] **Workshops** — done by the client (seen 9 Dec): seven real entries, none marked as example.
- [ ] **Programs** — the three invented examples are still in the repository, but Programi is switched off, so nothing is published (checked 17 Dec). Replace or delete them before switching it on.
- [ ] **Testimonials** — the four are real now, with full names (checked 17 Dec). Still to confirm: each person's consent.
- [x] **Blog** — done by the client (seen 9 Dec): nine posts.
- [ ] **All other texts** — home page, "Rad sa mnom", "Programi", contact, booking, footer.
- [ ] **SEO titles and descriptions** — review the ones I wrote for each page.

## 4. Services to connect — accounts in the client's name

- [x] **Domain** — registered 17 Dec in the client's name at Loopia: `milicauzelac.rs` and `milicauzelac.com`. Guide 2, Step 6.
- [x] **Connect the domain to Netlify** — done 17 Dec. Primary address `https://milicauzelac.rs` (no `www`), HTTPS works, every other address redirects to it.
- [x] **Update `site_url` and `display_url`** in `public/admin/config.yml`, and the Homepage URL of the GitHub OAuth app — done 17 Dec.
- [x] **Brevo** (confirmation e-mails + newsletter) — done 26 Dec: account, authenticated domain, sender `kontakt@milicauzelac.rs`, `Newsletter` list, API key, five environment variables in Netlify. Guide: [docs/04-forms-newsletter-booking.md](docs/04-forms-newsletter-booking.md), Step 4.
- [ ] **Double opt-in template** in Brevo, then `BREVO_DOI_SABLON_ID` in Netlify — before the first newsletter (guide 4, Step 4, item 4).
- [x] **Confirmation e-mail tested** with the real service on 26 Dec (contact form: arrived, reply goes to her Gmail).
- [ ] **Newsletter sign-up** — sent from the site on 26 Dec; the client still has to confirm the address is in the `Newsletter` list.
- [ ] **Booking calendar** (Cal.com or Calendly) — account, connected calendar and video tool, "Uvodni razgovor" event; paste its link in the panel under Podešavanja. Guide 4, Step 5.
- [x] **Google Analytics 4** and **Google Tag Manager** — done 26 Dec (`G-GEGLF47F32`, `GTM-KCK7N3VT`), tested in Preview and published. Guide: [docs/03-analytics.md](docs/03-analytics.md), Parts A–D.
- [x] **Mark key events** in GA4 and add the custom dimensions; set data retention to 14 months (guide 3, Part E) — done 26 Dec.
- [ ] **Test the "booking completed" event** once the calendar is connected (guide 3, section "booking_complete, once a booking calendar is connected"). It could not be tested without a real calendar.
- [x] **Confirm nothing from Google loads before consent** — checked live on 26 Dec with the published container: no request to Google before a choice or after "Samo neophodni". (Cookies set by an earlier "accept" stay in the browser; see point 7 in the 26 Dec section at the top.)
- [x] **Google Search Console** — done 17 Dec under your Google account as a **Domain** property: TXT record `google-site-verification=…` on `milicauzelac.rs` in Netlify DNS (keep it, Google rechecks it). Indexing of the home page requested the same evening. The client was added as Owner the same evening.
- [ ] **UTM links** — give the client the ready-made links for Instagram, LinkedIn and the newsletter (table in guide 3).
- [ ] **Meta Pixel** — only when paid advertising starts (guide 3).

## 5. Legal — client and a lawyer

- [ ] **Fill in the `[Upisati: …]` placeholders** in the privacy policy: who handles the data, address, retention periods, the newsletter and booking services actually used.
- [ ] **Update the cookie policy** if the tools differ from what it lists.
- [ ] **Have a lawyer review both documents** and the cookie banner before launch (the brief asks for this).

## 6. Hosting after launch — choose a path

Guide 2, section "Two ways to go live". Everything done so far is valid for both. Decide before the domain is connected.

- [x] **Decide with the client:** decided 17 Dec, **Path A** (site stays in your Netlify Pro team, her domain points at it, paid hosting arrangement in writing). Path B (everything moves to her own accounts, as the brief asks) stays possible later.

### Path A — keep hosting in your team

- [x] Connect the client's domain to the existing project (section 4 above) and update the addresses in `public/admin/config.yml` and the OAuth app — done 17 Dec.
- [x] **Your** e-mail removed from Forms → Submission notifications on 17 Dec; only the client's is left. Submissions are still stored in Netlify under Forms.
- [ ] **Written hosting agreement** — monthly price, domain renewal, who edits content, yearly software update, and that she can move to her own accounts at any time (Path B).
- [ ] Ask the lawyer whether the privacy policy must name you as the hosting account holder.
- [ ] Optional: transfer the GitHub repository to the client now; then relink it in Netlify and update `repo:` in `public/admin/config.yml`. Keep it public.

### Path B — full handover to the client's accounts

Guide 2, section "Handing over to the client"

- [ ] Client creates a **Netlify** account. (GitHub account `MilicaUz12` exists since 20 Nov; check that two-factor authentication is on.)
- [ ] **Transfer the GitHub repository** to the client; the client adds you back as a collaborator. **Keep it public** — on Netlify's Free plan a private repository only builds commits from one person.
- [ ] Point your local folder at the new address (`git remote set-url …`) and update `repo:` in `public/admin/config.yml`.
- [ ] **Create the Netlify project in the client's account** and redo: repository link, OAuth app (under the client's GitHub), build hook, form notifications (yours and hers were set on 23 Nov in your project and do not move), environment variables. Switch off the visitor login wall there too if their team has it on.
- [ ] **Move the address / domain** from your project to theirs.
- [ ] Export any real form submissions from your project, then **delete your Netlify project and your OAuth app**.
- [ ] Choose the client's **Netlify plan** — Free allows about 20 publishes a month; Personal is about $9 a month.

### Both paths

- [ ] **30-minute walkthrough** of the editing panel with the client, using [docs/UPUTSTVO-ZA-UREDJIVANJE.md](docs/UPUTSTVO-ZA-UREDJIVANJE.md).
- [ ] **Agree maintenance in writing** — domain renewal, hosting, who edits content, a yearly update of the site's software.

## 7. Launch day

Full ordered list: [docs/05-launch-checklist.md](docs/05-launch-checklist.md), "Launch day, in order"

- [ ] No example or placeholder content left. This should print nothing:

```bash
grep -rniE "upiši|upisati|tvojdomen|primer: true" src/content
```

- [x] Every form in use tested on `milicauzelac.rs` on 17 Dec by you: contact, newsletter, workshop sign-up and booking request all arrived by e-mail. (The program inquiry form is not published while Programi is switched off.)
- [x] **Switch on Google indexing** — done 17 Dec by you in the panel (Podešavanja → Opšta podešavanja → SEO (Google) → "Dozvoli Google-u da prikazuje sajt"). Checked live: pages say `index, follow`; `/stil/`, `/hvala/` and `/admin/` stay hidden.
- [x] `https://milicauzelac.rs/robots.txt` says `Allow: /` and names the sitemap (17 Dec). The sitemap lists 28 pages, all on `milicauzelac.rs`, all open.
- [x] `sitemap-index.xml` submitted in Search Console on 17 Dec, status Success ("Discovered pages 0" is normal on the first day). Indexing of the home page requested the same evening.
- [x] **PageSpeed Insights** run on 17 Dec with the real photos in. Home page, phone: Performance 100, Accessibility 100, Best Practices 100, SEO 100 (LCP 1.1 s, CLS 0, TBT 0 ms); desktop: 100 in all four (LCP 0.4 s). Blog post "Burnout…", phone: 100 in all four (LCP 1.4 s). Reports: https://pagespeed.web.dev/analysis/https-milicauzelac-rs/bz0bkutbgvs9d8ae74m8ut?form_factor=mobile and https://pagespeed.web.dev/analysis/https-milicauzelac-rs-blog-burnout-znaci-koje-ne-treba-ignorisati/wusxqzno0e78jftjfgey1h?form_factor=mobile

## 8. Not verified yet — worth knowing

- ~~Whether **Save** in the panel really skips a deploy~~ — confirmed: her saves arrive as `[skip ci]` commits and go live only with **Publish Changes**.
- ~~Uploading a photo through the panel~~ — confirmed: 23 photos uploaded by the client.
- ~~Confirmation e-mails against the real Brevo service~~ — confirmed 26 Dec. Newsletter sign-up into the Brevo list: sent, waiting for the client to confirm she sees the contact.
- The double opt-in call to Brevo (no template yet).
- The "booking completed" analytics event.
- ~~Speed with the client's real photos~~ — measured 17 Dec, 100 in all four categories (section 7).

## 9. Ideas for later

- English version of the site.
- Blog category pages and search, once there are 15 or more posts.
- Online payment or a course platform for the programs.
- A free PDF guide delivered by e-mail in exchange for a newsletter sign-up.

---

## Housekeeping

- [x] **Netlify command-line tool's access revoked** (13 Nov). It was authorized only for the first deploy. It is signed out on this computer, its stored key is deleted, and the authorization was revoked in Netlify's user settings. To use the tool again, run `npx netlify-cli login`.

- **Commits are authored as "Murmix"** with your e-mail, set for this project only. The client will see that in the history after the transfer.
