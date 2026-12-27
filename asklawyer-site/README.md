# asklawyer.ca — landing page (draft)

A single static page: `index.html`. No build step, no external requests (system fonts, inline CSS/JS), light and dark themes.

## What it does
- **Triage:** the visitor picks an area of law and gets a short, plain-words pointer; the choice pre-fills the request form.
- **Two paths:** do it yourself with CourtPilot (free tier + $49 Matter Pass), or request a fixed-fee consultation with an Ontario-licensed lawyer.
- **Request form:** opens the visitor's email app with the request filled in. Nothing is sent or stored by the page itself.
- **For lawyers:** recruitment section (flat listing fee, no referral fees).
- **Disclaimers:** not a law firm; advice comes only from LSO-licensed lawyers; no lawyer–client relationship until a lawyer accepts.

## Before launch (search the file for `TODO(owner)`)
1. Real contact inbox (`CONTACT_EMAIL`), or replace the mailto with a form endpoint.
2. Confirm the Matter Pass price ($49 / 90 days / one matter).
3. Set the consultation fee and length once lawyers are signed up.
4. `app.courtpilot.ca` must be deployed before the CourtPilot button works.
5. Confirm the lawyer listing-fee model with the LSO before taking any lawyer's money.
6. Align the privacy FAQ answer with the final CourtPilot privacy policy; add real Privacy and Terms pages.

## Preview locally
```bash
python3 -m http.server 8080 --directory asklawyer-site
```

## Deploying to asklawyer.ca
`.github/workflows/deploy-asklawyer.yml` publishes this folder with GitHub Pages on every change to `main`.

One-time setup:
1. GitHub: repo **Settings -> Pages -> Build and deployment -> Source: GitHub Actions**.
2. Same page: **Custom domain** `asklawyer.ca`, then tick **Enforce HTTPS** once it is offered.
3. At the domain registrar, set these DNS records:
   - `A` records for `asklawyer.ca`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www`: `rmwaqas1.github.io`
4. GitHub: **Actions -> Deploy asklawyer.ca -> Run workflow** (or push any change to this folder).

