# StrengthMap: status and owner actions

Live page: https://sakhi-pk.github.io/Niche-selcetion-4-Linkedin/

## How a visitor gets the report (24 Dec 2026 update)
- On screen, straight after the last question.
- **Download PDF**: a real PDF file made in the browser (vendor/jspdf.umd.min.js, jsPDF 2.5.2, MIT licence, served from this repo so no outside site is needed). If the PDF can't be made, the report downloads as a web page file instead.
- **Send to my WhatsApp**: opens WhatsApp with a report summary. It opens the visitor's own chat if they gave their number, otherwise they pick "Message yourself". The visitor presses send; the page cannot send WhatsApp messages by itself.
- **Email it to me**: opens the visitor's own mail app with the summary, addressed to them.
- **Automatic email copy** (EmailJS): only works once the owner reconnects EmailJS (see below). The page no longer depends on it.

## LinkedIn profile field
Optional field on the final form. Accepts links like linkedin.com/in/name (with or without https, www or a country prefix) and saves them as https://www.linkedin.com/in/name/. It goes into the owner lead email, the report, the PDF and the "Get one free tip on WhatsApp" message. If the visitor left it blank, the tip button asks for it first.

## Owner actions
1. EmailJS: reconnect the Gmail service `service_jdnbsa9` (EmailJS warned on 27 Nov 2026 that it failed 3+ times), and set the template's To Email to `{{to_email}}`.
2. FormSubmit: open the "Activate FormSubmit on https://sakhi-pk.github.io/" email (arrived 23 Dec 2026) and click Activate, or owner lead emails won't arrive.
3. Confirm the 557,655-impressions line in question 3.

## Still pending
Checkout page URL (CONFIG.PLAYBOOK_PAGE_URL), playbook PDF delivery, automatic delivery.
