# MND Automotive — car sourcing & car finance (design preview)

A 5-page website concept for **MND Automotive**, 55 Oxford Road, Middlesbrough, built on the DSC
Prestige v2 dealer template, re-themed in MND red and stripped of everything car-stock related.

**This is a design preview, not the live site.** Every page carries `noindex, nofollow` and a
`Disallow: /` robots.txt.

## Pages

| Page | URL |
|---|---|
| Homepage | https://dealersales.github.io/mnd-sourcing-preview/ |
| Car Sourcing | https://dealersales.github.io/mnd-sourcing-preview/car-sourcing.html |
| Finance | https://dealersales.github.io/mnd-sourcing-preview/finance.html |
| About Us | https://dealersales.github.io/mnd-sourcing-preview/about-us.html |
| Contact | https://dealersales.github.io/mnd-sourcing-preview/contact.html |

Plus `privacy.html` and `complaints-policy.html`, linked from the footer only.

## What is real

- All dealer details are MND Automotive's own: 55 Oxford Road, Middlesbrough TS5 5DZ ·
  07711 080496 · mnd-automotive@proton.me · WhatsApp · YouTube.
- MND Automotive Ltd is authorised and regulated by the FCA for consumer credit activities
  (FRN 1062215, register checked 29 December 2026), so the finance page carries a credit broker
  statement. No APR is quoted: MND does not publish rates, so the site promises a written quotation
  instead of inventing one.
- Photography, logo and hero images are MND's own assets from mndautomotive.com.

## What does not work in this preview

This is static HTML exported from the PHP build, so anything server-side is inert:

- **The contact and sourcing brief forms do not send.** They show a notice instead. The live build
  posts to MND's Carro lead endpoint via `_sendenquiry.php`.
- No stock search, no vehicle pages — there is no stock on this site by design.

## Where the source is

The working PHP build lives in the private `dealersales/mnd-sourcing-build` repo: template,
config and the same page sources rendered here.
