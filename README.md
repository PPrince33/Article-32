# Article 32 – Letter Petition Generator

A simple, single-page website that helps citizens draft a **Letter Petition under Article 32**
to the Supreme Court of India and open it, pre-filled, in their own Gmail.

It relies on the Court's **Epistolary Jurisdiction** — the established practice of treating a
letter addressed to the Chief Justice of India as a petition under Article 32.

The current letter concerns the **"Chalo Sansad" student march on 20 July 2026** and the alleged
police baton charge, tear gas, arbitrary invocation of Section 163 BNSS, and internet shutdown, citing
*Mazdoor Kisan Shakti Sangathan v. Union of India* (2018) on blanket prohibitory orders. It asks the
Court for suo motu cognizance, an independent inquiry, guidelines on Section 163 BNSS, and relief for
the injured.

## How it works

1. The user fills in their name, address, and (optionally) contact/ID details and a description of any evidence.
2. Clicking **Open in Gmail** opens a pre-filled draft in the user's own Gmail.
3. The user reviews the letter, **attaches screenshots / raw video** via the 📎 icon, and sends it themselves.

Nothing is collected or transmitted by the site — everything runs in the browser, and the email is
only ever a draft until the user personally sends it.

## Recipient

The petition is addressed to:

- `supremecourt@nic.in` — **verified** official correspondence address of the Registrar, Supreme Court
  of India, Tilak Marg, New Delhi-110001 (listed on sci.gov.in and india.gov.in).
- `pil-cell@sci.nic.in` — the Public Interest Litigation (PIL) Cell of the Supreme Court, used for
  letter-petitions and PIL correspondence.

> Note: `pil-cell@sci.nic.in` could not be independently confirmed on a public official page; it is
> included as a PIL-specific address. Because both addresses are used, a bounce on one does not stop
> delivery to the other.

## Required fields

**Name and Address are mandatory.** The Supreme Court does not entertain anonymous petitions, so the
generator will not open Gmail until both are filled. All other fields are optional.

## Legal references (as used in the letter)

- **Article 32** – Right to constitutional remedies (basis for the petition).
- **Article 19(1)(a)** – Freedom of speech and expression.
- **Article 19(1)(b)** – Right to assemble peaceably and without arms.
- **Article 21** – Right to life and personal liberty.
- **Section 163, Bharatiya Nagarik Suraksha Sanhita, 2023** – successor to Section 144 CrPC.

## Petition counter

The page shows a public tally of **petitions generated through this page**. It increments only when a
visitor clicks **Open in Gmail** (not on page load), and records an **anonymous +1 only** — no names,
addresses, or letter content. It uses the free [Abacus](https://abacus.jasoncameron.dev) counter
service (namespace `article-32-petitions-pprince33`, key `count`).

Caveats:
- It counts *petitions generated*, **not confirmed sends** — the actual "Send" happens inside Gmail,
  which this page cannot see.
- The counter is public and can be inflated by repeat clicks or bots; treat it as a rough indicator.
- If the counter service is unavailable, the number is simply hidden and the petition still works.

To reset or self-host the count later (e.g. a Google Apps Script + Sheet under your own account, which
keeps the data within Google — already in the loop since the tool opens Gmail), swap the
`COUNTER_BASE`/`incrementCount`/`loadCount` logic in `index.html`.

## Disclaimer

This is a citizen-built tool, **not affiliated** with the Supreme Court of India or any government body.
It is **not legal advice**. For a formal Public Interest Litigation, consult a practising advocate.

## Running locally

It's a static file — just open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying with GitHub Pages

Push to the `main` branch, then in the repository go to **Settings → Pages** and select the `main`
branch as the source. The site will be published at `https://<username>.github.io/Article-32/`.
