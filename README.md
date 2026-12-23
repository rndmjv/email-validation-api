# Email Validation API: What It Should Check, What It Should Cost, and Where Mailboxlayer Fits

Bad email addresses are quiet until they aren't. They bounce, they drag your sender reputation down, and they turn your signup funnel into a guessing game. An email validation API fixes this at the source: one HTTP call while the user is still on your form, a verdict before the address ever reaches your database. The question isn't whether you need one — it's which one, and how much of what you're paying for you'll actually use.

This article walks through how these APIs work, what a fair price looks like, and an honest comparison of Mailboxlayer (by APILayer) against the alternatives people usually shortlist — emailvalidation.io, email-validation.org, ZeroBounce, and Mailgun. All prices below are from the official pages as of December 2026.

## Mailboxlayer plans at a glance

Mailboxlayer prices every API call the same way: one request equals one validation. If you blow through your monthly allowance, overage kicks in automatically per request (billed at the rate listed per plan) so your forms never go dark — and you get email notifications at 75%, 90%, and 100% of your quota before that happens. Yearly billing saves up to 15% depending on the plan.

| Plan | Price | What's included | Where to buy |
| --- | --- | --- | --- |
| **Free** | $0/mo | 100 API requests, non-commercial use only, no support. Syntax & typo check, free/disposable provider databases, quality score | [Get the free Mailboxlayer key](https://apilayer.com?fpr=li-5f6bd9) |
| **Basic** | $14.99/mo | 5,000 requests, commercial use, standard support. Adds real-time SMTP check, MX-records check, 256-bit HTTPS, catch-all detection. Overage: $0.011992 per request | [Start with the Basic plan](https://apilayer.com?fpr=li-5f6bd9) |
| **Professional Plus** | $74.99/mo | 50,000 requests, everything above plus the bulk endpoint (25 emails per request). Overage: $0.0059992 per request | [Choose Professional Plus](https://apilayer.com?fpr=li-5f6bd9) |
| **Enterprise Plus** | $249.99/mo | 250,000 requests, bulk endpoint raised to 100 emails per request. Overage: $0.00399984 per request | [Choose Enterprise Plus](https://apilayer.com?fpr=li-5f6bd9) |
| **Custom** | Contact sales | Unlimited requests, dedicated technical support, volume pricing | [Talk to APILayer about a custom plan](https://apilayer.com?fpr=li-5f6bd9) |

For volume buyers, the per-validation math looks like this: Basic works out to roughly $0.003 per check, Professional Plus to about $0.0015, and Enterprise Plus to $0.001 — before the yearly discount. That's a real question to ask any provider, because list price per plan rarely tells you what a single check actually costs at your volume.

## How the check actually works

A good validation API never sends an email. Mailboxlayer runs the same layered pipeline most serious providers do:

1. **Syntax and typo check** — it parses RFC grammar and catches the classic `@outlooks.com` / `@gnail.com` mistakes, returning a did-you-mean suggestion.
2. **Provider classification** — a daily-updated database separates free providers (gmail, yahoo), disposable services (mailinator and friends), and role addresses from real business domains.
3. **MX-records check** — does the domain even have mail servers configured to receive mail?
4. **Real-time SMTP check** — the API talks to the receiving mail server and asks whether it would accept this mailbox, ending the conversation before any message is sent.
5. **Catch-all detection** — some domains accept *every* address, valid or not. Knowing this changes how much you trust a "valid" result.
6. **Quality score** — a numeric score rolls all of this into one filterable value, which is what you'll actually gate your signup flow on.

Integration is as simple as REST gets. Sign up, grab your access key, and validate by passing the address into the request URL:

bash
curl "https://api.apilayer.net/mailboxlayer/api/check?access_key=YOUR_KEY&email=anna@example.com"


There's also a `/bulk_check` endpoint for validating several addresses in one request — but note it's capped at 25 emails per request on Professional Plus and 100 on Enterprise Plus. This is not a tool for scrubbing a 50,000-row CSV; it's built for validating addresses as they enter your system.

## Where Mailboxlayer is genuinely the right pick

Mailboxlayer's strength is its shape. One lightweight endpoint, straightforward URL parameters, JSON back, quality score included. If your use case is real-time validation at the point of entry — signup forms, checkout, in-app address collection — that simplicity means you'll be integrated in an afternoon, and the score-based filtering does most of the thinking for you. It holds a 4.3/5 rating on G2, from a small review base (11 reviews), so read that as "consistently decent" rather than "battle-tested at scale."

The free tier is also a legitimate way to evaluate it: 100 requests, a real key, no credit card. Just know two things before you build on it. First, it's licensed for non-commercial use only — a side project or evaluation, not a production SaaS. Second, on the free plan you get the syntax, provider-database, and scoring layers; the deeper SMTP and MX checks, catch-all detection, and HTTPS encryption are paid-plan features.

One thing worth flagging that most comparisons skip: authentication is via `access_key` in the query string. That means your key can end up in server access logs and browser history. It's fine for prototyping, but if key hygiene matters to you, factor that into the decision — some competitors (like emailvalidation.io) specifically push key-in-header auth for this reason.

## Where it isn't — and who wins instead

Fair comparisons mean saying when a competitor is the better tool.

**Cleaning large existing lists.** This is Mailboxlayer's weakest area. The bulk endpoint handles at most 100 emails per request, and only from Professional Plus up; there's no CSV upload dashboard. If your job is "I have 200,000 addresses from three years of trade shows," emailvalidation.io is purpose-built for it — a single bulk job takes up to 100,000 addresses, charges you only for definitive results (unknowns and invalid formats are free within fair use), and its plans start at $8.99/month for 10,000 validations, which undercuts Mailboxlayer's per-check cost at comparable volume.

**Occasional pay-as-you-go cleaning.** If you validate a list twice a year and don't want a subscription, email-validation.org sells one-time credit packs ($22 for 10,000, valid 24 months), gives new accounts up to 500 free credits, and backs its bulk valid/invalid results with a 99.2% accuracy guarantee. ZeroBounce occupies similar territory with one-time pricing and unusually deep result metadata (sub-statuses like greylisted, mailbox_not_found, disposable, toxic) plus enormous real-time rate limits — 80,000 requests per 10 seconds.

**Already sending through an email platform.** Mailgun bundles validation into its sending stack, cross-references addresses against a database built from over 450 billion emails, and reports result delivery in under 200 ms. If Mailgun is already your ESP, adding its validation API is less integration work than bolting on a third vendor — though validation-as-a-bundle is rarely the cheapest per-check option.

**A smaller monthly API allowance with a paid plan.** MailboxValidator starts at $29.95/month for 3,000 queries, which only makes sense for low-volume, high-stakes checks.

## The decision, plainly

- **Validating addresses as users type them, inside your own app, at moderate volume?** Mailboxlayer is the cleanest fit: simple REST, quality scoring, catch-all detection from the Basic plan up, and a free key to prove it works before you pay anything. 👉 [Grab the free key and try it against your own domain list](https://apilayer.com?fpr=li-5f6bd9)
- **Scrubbing huge lists on a budget?** emailvalidation.io's bulk jobs and pay-for-definitive-results metering will cost you less.
- **Twice-a-year cleaning without a subscription?** email-validation.org's one-time packs, or ZeroBounce if you want the richest per-address metadata.

One practical note on Mailboxlayer before you commit: the monthly request count is a hard allowance, and automatic overage billing switches on the moment you hit 100% — there's no hard cap by default. If your traffic is spiky, that's a feature (no failed validations during a launch); if you'd rather be cut off than billed extra, watch the 75% and 90% notification emails and size your plan accordingly.

Start with the free tier and run your real traffic patterns through it for a week. If the checks are catching what you need at the volume you have, the [Basic plan at $14.99/month](https://apilayer.com?fpr=li-5f6bd9) is the natural next step — and if you outgrow it, the per-request price keeps dropping as you climb, which is exactly how a validation API should scale.
