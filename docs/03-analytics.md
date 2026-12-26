# 3. Analytics — Google Analytics 4 and Tag Manager, step by step

Rewritten on 17 Dec 2026 for the live site, `https://milicauzelac.rs`. Follow Parts A to F in order. The reference sections after them explain what the site already does.

**Done on 26 Dec 2026.** Parts A to E were carried out that day under the client's Google account: Measurement ID `G-GEGLF47F32`, container `GTM-KCK7N3VT`. The steps below were corrected the same day wherever Google's screens differed from the first version of this guide, so they describe what was actually clicked.

**What you will have at the end:** the client sees how many people visit, where they come from, which pages they read, and how many send a form or click to book a call.

**What the three tools are:**

- **Google Analytics 4 (GA4)** collects and shows the numbers.
- **Google Tag Manager (GTM)** is the container that loads Analytics onto the site. The site has one slot for a GTM ID; everything else is set up inside GTM, without touching the site's code.
- **Search Console** shows how the site appears in Google search. It is already done (17 Dec).

**Time:** about one hour. Only Part A needs the client (15 minutes).

**Cost:** one publish of the site (15 Netlify credits), in Part B. Nothing else in this guide publishes the site.

Menu names in Google's tools shift from time to time. If a label differs, look for the closest match.

---

## Before you start

- [ ] The client is on a call, signed in to the Google account that should own the data.
- [ ] You know which of your Google e-mail addresses she should add.
- [ ] You can sign in to the panel at `https://milicauzelac.rs/admin/`.
- [ ] A place to write down two codes: the **Measurement ID** (`G-…`) and the **Container ID** (`GTM-…`).

---

## Part A — With the client: create the two accounts (15 min)

She does the clicking, on her screen, under her Google account.

### A1. Google Analytics

1. Open [analytics.google.com](https://analytics.google.com) and click **Start measuring**.
2. **Account name:** `Milica Uzelac`. Leave the data-sharing boxes as they are and click **Next**.
3. **Property name:** `Sajt`. **Reporting time zone:** Serbia. **Currency:** Serbian Dinar (RSD). Click **Next**.
4. **Business details:** pick the closest industry and the size "Small". Click **Next**.
5. **Business objectives:** tick **Generate leads**. Click **Create**.
6. Accept the Terms of Service (choose Serbia in the country list first).
7. **Choose a platform:** click **Web**.
8. **Website URL:** `milicauzelac.rs`. **Stream name:** `Sajt`. Click **Create & continue**.
9. A window with installation instructions opens. **Close it.** The site already contains the equivalent code.
10. Write down the **Measurement ID**. It is at the top right of the stream page and looks like `G-XXXXXXXXXX`.

### A2. Google Tag Manager

1. Open [tagmanager.google.com](https://tagmanager.google.com) and click **Create account**.
2. **Account name:** `Milica Uzelac`. **Country:** Serbia.
3. **Container name:** `milicauzelac.rs`. **Target platform:** **Web**. Click **Create**.
4. Accept the Terms of Service.
5. A window with two code snippets opens. **Close it.** The site already contains the equivalent code.
6. Write down the **Container ID**. It is at the top of the page and looks like `GTM-XXXXXXX`.

### A3. She adds you, so you can do the rest alone

1. **Analytics:** gear icon **Admin** (bottom left) → **Account access management** → blue **+** → **Add users** → your e-mail → role **Administrator** → **Add**.
2. **Tag Manager:** **Admin** tab → in the **Account** column, **User Management** → blue **+** → **Add users** → your e-mail → Account permission **Administrator** → for the container tick **Publish** → **Invite**.
3. You open [tagmanager.google.com](https://tagmanager.google.com) under your own account and accept the invitation shown at the top. Analytics needs no acceptance.

The client is no longer needed after this.

---

## Part B — Connect Tag Manager to the site (5 min, one publish)

1. Open the panel: `https://milicauzelac.rs/admin/`.
2. Left menu: **Podešavanja** → **Opšta podešavanja**.
3. Open the section **Analitika i kolačići**.
4. In **Google Tag Manager ID**, paste the Container ID (`GTM-XXXXXXX`).
5. Arrow next to **Save** → **Save and Publish**. Wait about a minute.

That is the only change the site needs.

---

## Part C — Set up Tag Manager (20 min)

All of this is in [tagmanager.google.com](https://tagmanager.google.com), inside the container `milicauzelac.rs`. Nothing here is live until Part D, step 8.

### C1. Consent overview

1. **Admin** tab → in the **Container** column, **Container Settings**.
2. Under **Additional Settings**, tick **Enable consent overview**. Click **Save**.

### C2. The Google tag (basic Analytics)

1. Left menu **Tags** → **New**.
2. Click **Tag Configuration** → **Google Analytics** → the first entry, **Google Analytics** (marked "New" in Dec 2026; it replaced the entry that used to be called "Google Tag").
3. **Measurement ID:** `G-XXXXXXXXXX`.
4. **Triggering** is already set to **Initialization - All Pages**. If it is empty, choose that.
5. Name the tag (top left) `GA4 – Google tag`. Click **Save**.

If Tag Manager opens a screen called **Google tag gateway** on the way, close it. It is an optional feature for other hosting platforms and is not used here.

### C3. Four variables

Left menu **Variables** → scroll to **User-Defined Variables** → **New** → **Variable Configuration** → **Data Layer Variable**. Create these four, one at a time. The first column is the title at the top left of the screen; the second goes in the field **Data Layer Variable Name** and must be exactly as written, without `dlv –`:

| Name of the variable (top left) | Data Layer Variable Name |
| --- | --- |
| `dlv – form_name` | `form_name` |
| `dlv – mesto` | `mesto` |
| `dlv – naziv_stavke` | `naziv_stavke` |
| `dlv – file_name` | `file_name` |

### C4. One trigger for all the site's events

1. Left menu **Triggers** → **New** → **Trigger Configuration** → **Custom Event**.
2. **Event name:** paste this line exactly:

```
^(form_start|generate_lead|booking_click|booking_request|booking_complete|newsletter_signup|workshop_signup|file_download|email_click|phone_click|social_click|announcement_click|program_click)$
```

3. Tick **Use regex matching**.
4. Leave **This trigger fires on** at **All Custom Events**.
5. Name it `CE – događaji sajta`. Click **Save**.

### C5. One tag that sends all of them to Analytics

1. **Tags** → **New** → **Tag Configuration** → **Google Analytics** → **Google Analytics: GA4 Event**.
2. **Measurement ID:** `G-XXXXXXXXXX`.
3. **Event Name:** type `{{Event}}` (with the double curly brackets; it passes the event's own name through).
4. Open **Event Parameters** → **Add parameter**, four rows:

| Event Parameter | Value |
| --- | --- |
| `form_name` | `{{dlv – form_name}}` |
| `mesto` | `{{dlv – mesto}}` |
| `naziv_stavke` | `{{dlv – naziv_stavke}}` |
| `file_name` | `{{dlv – file_name}}` |

5. **Triggering:** choose `CE – događaji sajta`.
6. Name the tag `GA4 – događaji sajta`. Click **Save**.

### C6. Two container settings the new Google Analytics tag adds by itself

The tag from C2 adds two settings to the container (the **Settings** tab). Change both before publishing:

1. **Manage automatic event detection:** switch off **Form interactions** and **File downloads**. The site sends its own form and download events; leaving these on counts them twice. Leave page views, scrolls, outbound clicks and video engagement on. **Save**.
2. **Allow user-provided data capabilities:** switch it off and save. It permits Google's tag to include data visitors type into forms, and the site is built to send no personal data to Google.

---

## Part D — Test, then publish the container (10 min)

1. In Tag Manager, click **Preview** (top right). Enter `https://milicauzelac.rs` and click **Connect**. The site opens in a new window.
2. On the site, click **Prihvati sve** in the cookie banner. **Until you do, the preview says it cannot connect. That is correct:** the site loads nothing from Google before consent. If the banner does not appear, click **Podešavanja kolačića** at the bottom of the page.
3. Go back to the preview tab (Tag Assistant). It should now say **Connected**.
4. On the site, do these and watch the left column of the preview after each:

| Do this on the site | Event that should appear |
| --- | --- |
| Click **Zakaži uvodni razgovor** in the header | `booking_click` |
| Type one letter in the contact form | `form_start` |
| Send the contact form (write TEST in the message; the client gets the e-mail) | `generate_lead` |
| Click the e-mail address in the footer | `email_click` |
| Click the Instagram icon | `social_click` |

5. Click any of those events in the left column. Under **Tags Fired** it should list `GA4 – događaji sajta`.
6. In Analytics: **Admin** → **Data display** → **DebugView**. The same events should appear within a few seconds.
7. Test the opposite. Open the site in a private window, click **Samo neophodni**, press F12, open the **Network** tab, type `google` in the filter and reload the page. There should be **no** request to `googletagmanager.com` or `google-analytics.com`.
8. Back in Tag Manager: **Submit** (top right) → version name `Prva verzija` → **Publish**.

On the Submit screen, two notices need no action. "You have tags that have not been configured for consent" is safe to ignore: Google's own tags check consent themselves, and the site does not load Tag Manager at all before the visitor accepts. "Add read-only account link" can stay on the recommended option.

If the preview says "Couldn't connect" and no cookie banner is visible, the browser has an older choice saved: scroll to the bottom of the site, click **Podešavanja kolačića**, accept, then click **Retry** and **Connect**. In the preview, lines such as "Link Click" and "Scroll Depth" come from Google's automatic detection, not from the site.

From this moment the numbers are collected for every visitor who accepts cookies.

---

## Part E — Analytics settings (10 min)

In [analytics.google.com](https://analytics.google.com) → **Admin**.

### E1. Key events (the actions that count as results)

**Data display** → **Events** → **Create event** (in Dec 2026 there is no separate "Key events" line; the list has a **Key events** tab). For each name below:

- type the name exactly;
- switch **Mark as key event** on;
- under **Default key event value** choose **Don't set a default key event value** (the preset is 1 US dollar per event);
- under **Choose how to create an event** choose **Create with code**. The other option, "Create without code", would invent the event from page views. Ignore any code it shows; the site already sends the event.

The six names:

- `generate_lead`
- `booking_request`
- `booking_complete`
- `workshop_signup`
- `newsletter_signup`
- `file_download`

"No stream data detected" next to each name is normal for the first hours. `close_convert_lead`, `qualify_lead` and `purchase` are added by Google when "Generate leads" is chosen as the objective; the site never sends them.

### E2. Custom dimensions (so the details show in reports)

**Data display** → **Custom definitions** → **Create custom dimension**. Scope **Event** for all three:

| Dimension name | Event parameter |
| --- | --- |
| `form_name` | `form_name` |
| `mesto` | `mesto` |
| `naziv_stavke` | `naziv_stavke` |

### E3. Data retention

**Data collection and modification** → **Data retention** → **Event data retention:** **14 months** → **Save**. The retention line in the privacy policy should name the same period.

### E4. Switch off the duplicate form tracking

**Data collection and modification** → **Data streams** → click the stream `Sajt` → gear icon next to **Enhanced measurement** → switch **Form interactions** and **File downloads** off → **Save**. The site sends its own, more precise form and download events; leaving both on counts them twice. The same two switches exist in the Tag Manager container (C6); keep the two places in agreement.

### E5. Optional: leave your own visits out

**Data streams** → the stream → **Configure tag settings** → **Show more** → **Define internal traffic** → **Create** → add your IP address and the client's. Then **Data collection and modification** → **Data filters** → **Internal Traffic** → set to **Active**. Home IP addresses change, so this is approximate.

---

## Part F — The next day: check that numbers arrive

1. Analytics → **Reports** → **Realtime**. Open the site in another tab, accept cookies, and you should see yourself within a minute.
2. A day later: **Reports** → **Acquisition** → **Traffic acquisition** should show the first visits.
3. Send the client the tagged links from [UTM links](#utm-links-for-instagram-linkedin-and-newsletters) below, so visits from her profiles are named correctly.

## If something does not work

| What you see | Cause and fix |
| --- | --- |
| Preview never says Connected | Cookies were not accepted on the site, or Part B was not published. Check that `GTM-…` appears in the page source after accepting. |
| Events appear in the preview but no tag fires | The regex in C4 was changed, or **Use regex matching** is not ticked. |
| Tag fires but DebugView is empty | Wrong Measurement ID in C2 or C5, or an ad blocker in your browser. |
| Realtime shows nothing after publishing | The container was saved but not published (Part D, step 8). |
| Numbers look low | Visitors who decline cookies are not counted at all. That is how the site is built, see below. |

---

# Reference

## What is already in the site

| Piece | Status | Where |
| --- | --- | --- |
| Cookie banner: accept / reject / customize, changeable later | Built | [`src/components/Kolacici.astro`](../src/components/Kolacici.astro) |
| Google Consent Mode v2, everything **denied** by default | Built | [`src/layouts/Osnovni.astro`](../src/layouts/Osnovni.astro) |
| Tag Manager loads **only after consent** | Built | same file |
| Events pushed to the data layer (table below) | Built | [`src/scripts/sajt.ts`](../src/scripts/sajt.ts) |
| No personal data in events (no names, e-mails, messages) | Built | same file |
| Field for the GTM ID and Search Console code | In the CMS | Podešavanja → Opšta podešavanja → Analitika i kolačići |

**How consent works here.** Nothing from Google or Meta loads when a visitor arrives. If they accept analytics and/or marketing cookies, the site records the choice, updates Consent Mode and only then loads Tag Manager. If they decline, Tag Manager never loads. This is the strict ("basic") version of Consent Mode, which is the safe reading of the Serbian law cited in the brief. The trade-off: visitors who decline are not counted at all, so GA4 numbers will be lower than real traffic.

## Events the site sends

| Event | Fires when | Parameters |
| --- | --- | --- |
| `page_view` | Each page load | automatic (GA4) |
| `form_start` | First keystroke in any form | `form_name` |
| `generate_lead` | Contact form or program inquiry sent successfully | `form_name`, `naziv_stavke` (program) |
| `booking_click` | Click on any "Zakaži uvodni razgovor" button | `mesto` (header, hero, footer…), `tekst_dugmeta` |
| `booking_request` | "Zatraži termin" form sent (used while no calendar is connected) | `form_name` |
| `booking_complete` | The embedded calendar reports a confirmed booking | — |
| `newsletter_signup` | Newsletter form sent, or newsletter box ticked in another form | `form_name` |
| `workshop_signup` | Workshop registration sent | `form_name`, `naziv_stavke` (workshop) |
| `file_download` | Click on a PDF / document link | `file_name`, `file_extension` |
| `email_click` | Click on the e-mail address | — |
| `phone_click` | Click on the phone number | — |
| `social_click` | Click on a social network icon | `mesto` (network) |
| `announcement_click` | Click on the link in the announcement bar under the header | `mesto` (`baner`), `tekst_dugmeta` |
| `program_click` | Click on a program's button (only while Programi is switched on) | `mesto` (program), `tekst_dugmeta` |
| `kolacici_izbor` | Visitor saves a cookie choice | `analitika`, `marketing` (true/false) |

`form_name` values: `kontakt`, `newsletter`, `prijava-radionica`, `zakazivanje`, `upit-program`.

`kolacici_izbor` is left out of the trigger in C4 on purpose: it is a technical signal, not something to report on.

`booking_click` and `booking_complete` are separate on purpose, as the brief asks: a click is interest, a completed booking is a result.

## `booking_complete`, once a booking calendar is connected

`booking_complete` cannot be tested before a real calendar is connected. After the calendar link is set (guide 4), make one real test booking on `/zakazivanje/` with GTM Preview open and cookies accepted. `booking_complete` should fire when the calendar shows its confirmation screen.

If it does not: calendar tools change their embed messages. The listener is at the bottom of [`src/pages/zakazivanje.astro`](../src/pages/zakazivanje.astro). As a dependable fallback, both Cal.com and Calendly can redirect to a page after booking. Set that to `https://milicauzelac.rs/hvala/?zakazano=1` and create a GTM *Page View* trigger on that URL which fires a `booking_complete` event.

## Google Search Console — done on 17 Dec 2026

Set up as a **Domain** property for `milicauzelac.rs`. The proof is a TXT record (`google-site-verification=…`) in Netlify DNS; it must stay there. The sitemap `https://milicauzelac.rs/sitemap-index.xml` is submitted, and the client is added as Owner.

To do the same for another site:

1. [search.google.com/search-console](https://search.google.com/search-console) → Add property → **Domain** → enter the bare domain.
2. Copy the TXT record Google shows. In Netlify: Domain management → Options next to the domain → Go to DNS panel → Add new record → type TXT, name `@`, value = the copied text.
3. Back in Search Console, click **Verify**.
4. Sitemaps → enter the sitemap address → Submit.
5. Settings → Users and permissions → add the other people.

## Meta Pixel (later, when ads start)

The brief asks only that integration be foreseen. It is: the "Marketinški" cookie category already exists in the banner and maps to Consent Mode's `ad_storage`.

When the client starts advertising:

1. Meta Business Suite (client's account) → Events Manager → Connect data sources → Web → **Meta Pixel** → copy the Pixel ID.
2. GTM → Tags → New → Custom HTML → paste Meta's base pixel code → **Advanced settings → Consent settings → Require additional consent for tag to fire → `ad_storage`** → Trigger: All Pages.
3. Add a second Custom HTML tag for conversions, e.g. `fbq('track', 'Lead');`, with a Custom Event trigger limited to `generate_lead|workshop_signup|booking_complete`, and the same consent requirement.
4. Add Meta to the privacy and cookie policies (the cookie policy already lists `_fbp`).
5. Test with the Meta Pixel Helper browser extension: no pixel requests before accepting marketing cookies, requests after.

## UTM links for Instagram, LinkedIn and newsletters

GA4 reads UTM tags automatically, with no site work. The client only has to use tagged links when sharing.

| Where the link is placed | Link |
| --- | --- |
| Instagram bio | `https://milicauzelac.rs/?utm_source=instagram&utm_medium=social&utm_campaign=bio` |
| Instagram story | `https://milicauzelac.rs/?utm_source=instagram&utm_medium=social&utm_campaign=story` |
| Instagram, workshop post | `https://milicauzelac.rs/rad-sa-mnom/grupne-radionice/NAZIV/?utm_source=instagram&utm_medium=social&utm_campaign=radionica-NAZIV` |
| LinkedIn post | `https://milicauzelac.rs/?utm_source=linkedin&utm_medium=social&utm_campaign=objava` |
| TikTok bio | `https://milicauzelac.rs/?utm_source=tiktok&utm_medium=social&utm_campaign=bio` |
| Facebook ad | `https://milicauzelac.rs/?utm_source=facebook&utm_medium=paid_social&utm_campaign=NAZIV-KAMPANJE` |
| Newsletter | `https://milicauzelac.rs/blog/NAZIV/?utm_source=newsletter&utm_medium=email&utm_campaign=2027-01` |

Rules that keep reports clean: always lowercase, no spaces (use `-`), and always the same spelling for a source (`instagram`, never `Instagram` or `ig`). Google's free **Campaign URL Builder** makes these links without typing.

Where to read the results: GA4 → Reports → Acquisition → **Traffic acquisition** → set the dimension to *Session source / medium* or *Session campaign*. Add the *Key events* column to compare channels by sign-ups, not only visits.

## Monthly KPI review (brief section 11)

| KPI | Where in GA4 / Search Console |
| --- | --- |
| Total visitors | Reports → Acquisition → Overview (Users, Sessions) |
| Traffic sources | Acquisition → Traffic acquisition |
| Most visited pages | Engagement → Pages and screens |
| Organic search | Search Console → Performance (clicks, impressions, queries, position) |
| Lead conversion | Engagement → Events → `generate_lead` ÷ Users |
| Booking conversion | `booking_request` (and later `booking_complete`) ÷ `booking_click` |
| Newsletter growth | `newsletter_signup` per month |
| Workshop conversion | `workshop_signup` ÷ views of the workshop page |

A saved **Exploration** in GA4 (Explore → Free form) with these metrics saves the client from clicking through reports each month. Looker Studio can turn the same data into a one-page dashboard if she wants something to glance at.
