# Email header triage

A single page that reads the headers of a suspicious email and shows what they actually say: the envelope sender, the reply address, the sending IP, how many servers handled it, and what the receiving server recorded for SPF, DKIM and DMARC. Then it lists what does not line up.

**Live: https://m2sp-ca.github.io/headertriage/**

Free, no account, no backend. The headers are read in the browser and nothing is uploaded.

## What it checks

- DMARC, SPF and DKIM results recorded in `Authentication-Results`
- Whether the `Return-Path` domain matches the `From` domain
- Whether `Reply-To` points somewhere other than the sender, which is the usual shape of an invoice scam
- A display name that is itself a different email address
- A `Message-ID` issued by a different domain
- A `Date` in the future, or a missing `Date`, `Received` or `Message-ID`

Each finding carries the exact header line it came from, so you can check the reasoning yourself.

## What it does not do

It does not query DNS, open links, fetch images or look at attachments. A clean result is not proof that an email is genuine, and a failing result is not proof of fraud on its own; it tells you what to confirm before you reply or pay anything.

## Use it

Open the page, paste the full header block, press **Check headers**.

- Gmail: open the message, three dots, **Show original**, copy the header block
- Outlook: **Message**, then **View**, then **Message details**
- Apple Mail: **View**, then **Message**, then **All Headers**

## Run locally

There is no build step and no dependency. Open `index.html` in a browser.

## Licence

Licensed under Apache 2.0. See [LICENSE](LICENSE).
