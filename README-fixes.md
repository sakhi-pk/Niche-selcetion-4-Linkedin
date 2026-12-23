# StrengthMap fixes (23 Dec 2026) — ready to publish, not live yet

Files: index.html (live-ready, PREVIEW_MODE false), sak-hashmi.jpg (photo), preview.html (same page, sends nothing).
Publish = replace index.html in sakhi-pk/Niche-selcetion-4-Linkedin and add sak-hashmi.jpg. Waits on SAK Hashmi's yes.

Broken before:
- Lead + report emails go through EmailJS Gmail service; EmailJS warned on 27 Nov it failed 3+ times in a row. No submission email since 18 Jun.
- June submissions reached the owner twice each; likely the EmailJS template's To field is fixed to the owner, so visitors never got a report (inference).
- "Unlock" panel promised the full LinkedIn Playbook PDF + 8 videos free for an email; no files configured; clashes with the PKR 999 playbook.
- Report CTA: LinkedIn roadmap + free call only; no playbook offer, no newsletter.
- 5-skill cap could be bypassed; validation only at the very end; progress counted position; nothing saved on refresh; brand statement pasted raw answers; Copy button relied on a browser-specific global.

Fixed:
- Owner lead via FormSubmit AJAX (needs one-time activation email click); visitor copy via EmailJS; local copy kept in the browser.
- Report next step: LinkedIn Engine OS Playbook PKR 999, Easypaisa Syed Ahmed Kabir Hashmi 03313506805, proof on WhatsApp 0313 2246946, refund line, PKR 4,999 strategy call, newsletter link, free WhatsApp tip. No claim of automatic delivery (untested).
- Per-question checks, working 5-skill cap, real answered count, autosave + resume, Back from the final form.
- Niche fit = skills + interests + keywords from written answers + type, shown as % fit with reasons; brand statement cleaned; skill gaps from the top niche; plan uses top niche's first step.
- Brand theme navy/gold/ivory/teal, Manrope + Inter, real photo.

Owner actions: reconnect EmailJS Gmail service and set template To Email = {{to_email}}; activate FormSubmit after first live test; confirm the 557,655-impressions line in Q3.
Pending (not invented): checkout page URL (CONFIG.PLAYBOOK_PAGE_URL), playbook PDF/chapters, automatic delivery.
