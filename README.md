# Article 32 – Letter Petition Generator

A simple, single-page website that helps citizens draft a **Letter Petition under Article 32**
to the Supreme Court of India and open it, pre-filled, in their own Gmail.

It relies on the Court's **Epistolary Jurisdiction** — the established practice of treating a
letter addressed to the Chief Justice of India as a petition under Article 32.

## How it works

1. The user fills in their name, address, and (optionally) contact/ID details and a description of any evidence.
2. Clicking **Open in Gmail** opens a pre-filled draft in the user's own Gmail.
3. The user reviews the letter, **attaches screenshots / raw video** via the 📎 icon, and sends it themselves.

Nothing is collected or transmitted by the site — everything runs in the browser, and the email is
only ever a draft until the user personally sends it.

## Recipient

The petition is addressed to the **verified** official correspondence address of the Supreme Court
Registrar:

- `supremecourt@nic.in` — The Registrar, Supreme Court of India, Tilak Marg, New Delhi-110001
  (listed on sci.gov.in and india.gov.in).

> An earlier draft also listed `pil-cell@sci.nic.in`. That address could not be verified against any
> official source, so it was removed to avoid the whole email bouncing.

## Legal references (as used in the letter)

- **Article 32** – Right to constitutional remedies (basis for the petition).
- **Article 19(1)(a)** – Freedom of speech and expression.
- **Article 19(1)(b)** – Right to assemble peaceably and without arms.
- **Article 21** – Right to life and personal liberty.
- **Section 163, Bharatiya Nagarik Suraksha Sanhita, 2023** – successor to Section 144 CrPC.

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
