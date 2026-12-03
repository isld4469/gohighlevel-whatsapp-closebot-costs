# GoHighLevel WhatsApp AI appointment setter: what it really costs, where the native bot breaks, and when to add CloseBot

A WhatsApp AI appointment setter inside GoHighLevel bills in four layers, not one: your GHL plan ($97 to $497 a month), a **$10 monthly WhatsApp add-on for each sub-account**, Meta's per-message fees passed through at a **default 1.05x multiplier**, and the AI itself ($50 or $97 a month per sub-account, or token billing). Add those up before you compare tools. The gap between a $157 build and a $250 build is almost always message volume, not the software you picked.

Two things changed recently enough that older guides get them wrong. GoHighLevel's Conversation AI can now reply and book on WhatsApp through a workflow action, so forum threads saying the booking bot doesn't work there are out of date. And since **October 1, 2026, Meta bills service messages after the first 1,000 per phone number each month**, with utility templates inside the 24-hour window billed too. Answering at volume on WhatsApp stopped being free.

Below is the cost math, the native bot's real limits on this channel, and the rule I'd use to decide whether a third-party agent like CloseBot earns its fee.

> For a single English-language location, GHL's own Conversation AI handles WhatsApp booking for **$50/month** on top of your plan. If you run WhatsApp for clients, or your leads write in Spanish and need judgment before they book, CloseBot Business is **$97/month** ($81/month billed yearly at $970) with up to 100,000 AI replies and no per-message fee. The free tier gives you 100 replies a month to test the difference. 👉 [See CloseBot's current plans and pricing](https://closebot.com/plans?fpr=li87)

## CloseBot plans, as its site lists them

CloseBot sells four tiers. Everything below was checked against its plans page in late 2026.

| Plan | Core limits | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| Free | 100 AI replies/month, 1 seat, unlimited AI agents | $0 | Monthly | [Start on the free tier](https://closebot.com/plans?fpr=li87) |
| Business | Up to 100,000 AI replies, unlimited team seats and training uploads, no per-message fee | $97/mo, or $81/mo billed yearly ($970) | Monthly or yearly | [Open Business](https://closebot.com/plans?fpr=li87) |
| Agency | White-label client portal, re-billing at your own markup, $0.012 per message | $397/mo | Monthly | [Open Agency](https://closebot.com/plans?fpr=li87) |
| Growth | HIPAA, quarterly audits, priority uptime and support | Custom quote | Custom | [Request a Growth quote](https://closebot.com/plans?fpr=li87) |

CloseBot's own pages don't agree on the entry price. A September 2026 post puts Business at $97/month; the plans page shows $81/month when you pay $970 up front for a year. Both are current, so read it as $97 monthly with a discount for annual commitment. Paid plans come with a **7-day trial**, and CloseBot states **no refunds**, which makes the trial the only exit ramp you get. The free tier is the safer test if you're not sure yet.

## What GoHighLevel's native bot does on WhatsApp

The native tool is a Conversation AI bot with Appointment Booking switched on. It reads an inbound message, checks the calendar you linked, offers open slots and books one inside the conversation, then hands off to your workflows for confirmations and reminders. WhatsApp sits alongside SMS, email, Facebook, Instagram and the website chat widget as a channel.

You build it three ways under AI Agents → Conversation AI. Guided Form Setup answers questions and writes the bot for you, which is the right starting point for a first build. Prompt Based Bot gives you the wording and booking rules directly. Flow Based Builder locks a fixed sequence of steps and uses the Book Appointment action to close.

Calendar choice matters more than it looks. Single Calendar books into one calendar and is the only option for Guided Form Setup and Flow Based Builder. Multiple Calendars picks a calendar from descriptions and keywords you write, and needs a fallback for when nothing matches. Services calendars work, but private services and online payment aren't supported there.

After a booking you can pause the bot so a human takes over, fire a workflow that sends confirmation and reminders, or have the bot share your booking link instead of booking. Running mode decides how much rope the bot gets: Off, Suggestive (it drafts, your team sends) or Auto-Pilot (it replies and books on its own). Run Suggestive for a week or two before switching to Auto-Pilot. It's the cheapest way to catch a bot that promises a slot your calendar doesn't have.

## Where WhatsApp itself gets in the way

Every message you send outside the 24-hour customer service window has to be a Meta-approved template. That single rule breaks most builds carried over from SMS. Reminder workflows, no-show follow-ups and snapshot automations written for text messages don't port to WhatsApp; each one needs a template submitted and approved before it can run. Plan the approval wait into your launch, not after it.

You get **one WhatsApp Business Account per sub-account**. If you wanted two numbers to split a launch between markets, that has to happen in two locations.

API throughput is shared. GoHighLevel documents a burst of 100 requests per 10 seconds and 200,000 requests a day per app per location. An integration that re-reads the CRM on every inbound message will eat that budget faster than you'd expect.

WhatsApp Flows, the in-chat booking form, carries four documented limits: calendars that require payment can't be used (WhatsApp has no payment processing), only default form fields are supported so custom fields need manual handling, recurring events aren't supported, and guest booking isn't available.

Two details worth knowing before you build one. Flows can be sent two ways: as a template button, or inside an open conversation using a Customer Service Window Check step followed by Send Flows on the Open branch, and that second path costs nothing. Separately, the first 1,000 service conversations for appointment booking through Flows are free each month. That's a Flows-specific allowance and a different thing from Meta's per-phone-number service message billing, so don't treat the two as one free tier.

And booking is only part of the sale. Deposits, payment links, installment reminders and post-call follow-up usually live in another tool, which splits the conversation across systems right when the lead is warm.

## The monthly bill, worked out

Take one location on GHL Starter, running the native bot on WhatsApp:

- GHL Starter: **$97/month**
- WhatsApp add-on: **$10/month**
- AI Employee Growth: **$50/month** (1,000 Conversation AI responses, then pay per use)

That's **$157 in fixed monthly cost** before a single message goes out. Meta's per-message fees land on top at the 1.05x pass-through rate, and any SMS the bot sends bills at your normal SMS rate.

Volume moves the AI line. At roughly 3,000 conversations a month you'd switch to AI Employee Unlimited at **$97**, taking the fixed stack to $204. Token billing is the other option, priced per model: GPT-4.1 Mini runs $0.40 per million input tokens and $1.60 per million output. A second location adds another $10 WhatsApp add-on and another AI charge, because both are billed per sub-account.

That per-sub-account structure is where agency math changes. Ten client locations on GHL's AI Employee Growth is $500 a month in AI alone, before WhatsApp fees. CloseBot bills Business at a flat $97 with unlimited team seats and no per-message fee, which is the comparison that matters if you're the one paying for every location. 👉 [Compare CloseBot's plans against your per-location AI spend](https://closebot.com/plans?fpr=li87)

## Native or third-party: the rule I'd use

Stay on GHL's native bot when you sell in English, your qualification is a handful of fixed questions, and you're comfortable building bots and workflows yourself. The native tool books, reschedules and cancels on your own calendars, and the marginal cost is already in your bill.

Reach for an outside agent when leads arrive in Spanish or Portuguese, when qualification needs judgment rather than a checklist, or when you want payments, event registrations and closer handoffs inside the same thread. Those are the cases where a general-purpose booking bot starts improvising.

CloseBot sits in that second category. It integrates natively with HighLevel and HubSpot, and its structure separates personas from job flows, so a qualification build can be reused across verticals instead of rebuilt per client. That reuse is the part agencies tend to underprice when they compare it to a $50 add-on. One caveat to settle before you pay: CloseBot's plans page doesn't break out channel coverage per tier, so confirm WhatsApp is supported in your specific build during the 7-day trial. If it isn't, you've spent a week and nothing else.

For reference, Fluxi is the other agent that comes up in this conversation. It writes appointments, pipeline stage, a "setter fluxi" tag and a briefing note back to GHL, reads what your team changes, uses the official WhatsApp API, and has no SMS channel and no calling. Its pricing is quoted privately rather than published, which makes it harder to budget than CloseBot's listed tiers.

## Who shouldn't buy any of this

If your booking flow runs on SMS and works, don't pay the $10 WhatsApp add-on or a third-party agent to duplicate it. WhatsApp earns its place when your leads already live there.

If you have one number and under a few hundred conversations a month, the native bot plus the free CloseBot tier is enough testing for a quarter. Buying Agency at $397 to serve one location is a $4,764 annual habit for features you won't touch.

If your launch is next week, WhatsApp is the wrong channel for it. Template approval is a gate you don't control, and a Flow that can't take a deposit will need a payment link bolted on afterward.

## Final call

One English-language location, straightforward qualification: **GHL Starter $97 + WhatsApp add-on $10 + AI Employee Growth $50**, and stay in Suggestive mode for the first two weeks.

Several client locations, or Spanish-language WhatsApp where the bot has to think before it books: **CloseBot Business at $97/month**, tested on the free 100-reply tier first. Go annual at $81/month only after the trial proves the build.

An agency reselling AI setters under its own brand: **Agency at $397/month**, where the white-label portal and $0.012 per-message re-billing are the actual product.

Four things to confirm before you enter a card anywhere: whether the plan covers the WhatsApp channel on your tier, whether limits count AI replies or whole conversations, what overage costs once you pass the cap, and whether you can downgrade mid-cycle. CloseBot doesn't refund, so the 7-day trial on paid plans is your only safety net, and the free tier is your only free one.

👉 [Start with CloseBot's free tier or pick a paid plan](https://closebot.com/plans?fpr=li87)
