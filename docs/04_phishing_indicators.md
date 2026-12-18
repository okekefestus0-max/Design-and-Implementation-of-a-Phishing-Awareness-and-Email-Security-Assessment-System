#Common Indicators of Phishing Emails

Include a concise, visual reference sheet in your deliverables covering the S.T.O.P. verification method:

1.	S – Sender Address: Inspect the full email address, not just the display name. Look for typosquatting (e.g., admin@micros0ft-support.com).
2.	T – Tone & Urgency: Treat demands for immediate action, threats of account suspension, or unexpected rewards as high-risk indicators.
3.	O– Out-of-Band Verification: Never reply to the suspicious email or use links inside it to verify a request; contact the sender via an official phone number or known internal directory.
4.	P – Preview Links: Hover over buttons and hyperlinks to inspect the true destination URL before clicking.



## Sender-related indicators
1. **Mismatched sender address** — display name claims to be a trusted brand, but the
   actual address is unrelated or suspicious (e.g. `admin@micros0ft-support.com`).
2. **Look-alike domains** — subtle misspellings (`paypa1.com`) or extra subdomains
   designed to look legitimate at a glance.
3. **Reply-To mismatch** — the "From" address looks fine, but replies are routed to a
   different address entirely.

## Content-related indicators
4. **Urgency and threats** — "your account will be suspended in 24 hours," "immediate
   action required."
5. **Generic greetings** — "Dear Customer" instead of the recipient's actual name.
6. **Poor grammar and spelling** — a weaker signal in modern, well-crafted attacks but
   still common and worth noting.
7. **Unusual requests** — being asked to pay via gift cards, wire transfer, or
   cryptocurrency, or to bypass normal approval processes.
8. **Too-good-to-be-true offers** — unexpected prizes, refunds, or rewards with no prior
   context.

## Link and attachment indicators
9. **Mismatched link text vs. actual URL** — hovering over a link reveals a destination
   different from what the text implies.
10. **Shortened URLs** (bit.ly, tinyurl) that hide the real destination.
11. **Unexpected attachments** — especially `.exe`, `.zip`, `.js`, or macro-enabled
    Office files (`.docm`, `.xlsm`).
12. **HTTP instead of HTTPS** on a page requesting credentials.

## Technical/header indicators
13. **Failed SPF/DKIM/DMARC authentication** — visible in email headers as
    `Authentication-Results: spf=fail` or similar (this links directly to the
    SPF/DKIM/DMARC analysis phase of this project).
14. **Received-path anomalies** — the email's routing history shows servers
    inconsistent with the claimed sender.

