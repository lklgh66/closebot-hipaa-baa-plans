# Best HIPAA Compliant AI Chatbot: Will CloseBot Sign a BAA, Which Plan Covers It, and Is $64 a Month Enough? (Full Plan Table + What Rivals Charge)

CloseBot lists HIPAA support on its Growth plan only, and Growth is custom-priced. The self-serve Core plan at $64 a month and the free plan don't carry it. So the straight answer to "is CloseBot HIPAA compliant" is that the company sells a compliant configuration, but you can't buy it off the pricing page at a published number.

That distinction decides the purchase for most clinics. If your bot only answers "what are your hours" and "do you take Aetna," you don't need the enterprise tier. If a patient types "my gum is bleeding since the implant," you do, and you need the paperwork signed before that message arrives.

> **What most readers should do:** run the Free plan ($0, 100 AI replies a month) to see whether the builder suits your front desk, then Core at $64/month for public-facing lead capture and booking. The moment patient details enter the chat, price the Growth plan, because that is the only tier where CloseBot lists HIPAA support. Paid plans are month to month with a 7-day trial and no setup fee.
>
> 👉 [Start with CloseBot's free plan and compare the paid tiers](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, in full

| Plan | Price | AI replies included | What you get | HIPAA support |
| --- | --- | --- | --- | --- |
| Free | $0 | 100 a month | 1 seat, unlimited agents, unlimited account connections and uploads | No |
| Core | $64/month | Up to 100,000 | Unlimited seats, advanced agent actions, 15+ templates, white-label client portal, rebilling of all costs, 24/7 human support | Not listed |
| Growth | Custom quote | Custom | HIPAA support, SLAs, quarterly audits, 99.998% priority uptime, priority support, dedicated builder | Yes, this tier only |

👉 [Start free](https://app.closebot.com/a?fpr=li87) · 👉 [See Core pricing](https://closebot.com/plans?fpr=li87) · 👉 [Ask about the Growth plan](https://closebot.com/plans?fpr=li87)

Agency accounts sit on a different meter. Agencies pay a flat $0.012 per message and can re-bill it to clients; business plans carry no per-message cost inside their included volume, and once you pass the limit you can switch on wallet-based overage protection. CloseBot says 1,000+ agencies run on the platform, and the white-label client portal is the feature that makes that model work.

## What "HIPAA compliant" actually means for a chatbot

There is no HIPAA certification from HHS or anyone else. A badge on a pricing page proves nothing on its own. A chatbot becomes part of a compliant setup when the vendor signs a business associate agreement covering the product you bought, and when the deployment keeps PHI inside services that agreement names.

Four checks catch most of the problems:

**Does the BAA cover the plan you're paying for?** This is where brands split. OpenAI offers a BAA on sales-managed Enterprise, ChatGPT for Healthcare and the API, but its help center says plainly that ChatGPT Business is not covered, and neither are Free, Plus or Pro. Fin's pricing page flags HIPAA support on the Expert tier only. SiteGPT signs on Enterprise only. Chatbase marks Enterprise as HIPAA-eligible and leaves the self-serve tiers unmarked. CloseBot follows the same pattern with Growth.

**Does the model provider sign too?** Every vendor touching PHI needs its own agreement, including whoever runs the language model. A chatbot platform that signs a BAA while routing prompts to an uncovered API has moved the problem, not solved it.

**Is the channel covered?** A compliant tool plugged into an uncovered channel is not a compliant workflow. Apple's iCloud terms bar covered entities from storing or sending PHI through it, which is why some vendors require you to work inside their own app. Zendesk's BAA excludes Marketplace apps, early access features and social messaging channels, and Contact Center customers have to sign an AWS BAA separately. Freshworks limits its BAA to the standalone version of Freshchat, and its configuration guide was last revised in February 2024, so check whether it still matches the product you're buying.

**Can you control retention, training and access?** Ask whether conversations train anyone's model, whether you can set a retention period and delete one patient's record, who holds the encryption keys, and whether every admin action lands in an exportable audit log.

Then sign before the first patient detail goes in, not after.

## Where CloseBot earns its place

CloseBot builds agents that qualify leads and book appointments on their own. They tag contacts, map custom fields, trigger CRM automations and send follow-ups off the back of the conversation. Native integrations run to HighLevel, LeadConnector and HubSpot, with Stripe wallets for agency billing.

The med spa case study on CloseBot's site is the clearest picture of the intended user. MedSpa Media Group runs 43 med spas, takes 800 to 900 inbound leads a week, sent 9,200 AI replies in a single month and reports about 251 team hours saved monthly with zero downtime. They started in April 2026 on the Growth plan, the one with HIPAA support and a dedicated enterprise builder. Their build-out list includes Zenoti auto-booking plus Boulevard, Vagaro, Mangomint and Aesthetic Record.

Reviews back the same profile. CloseBot holds 4.8/5 across 197 G2 reviews. The recurring praise is the split between Personas and Job Flows, which lets an agency build a qualification agent once and reuse the logic across verticals. The recurring complaint is that a weak pipeline, sloppy offer or vague follow-up logic gets scaled faster by the AI, and that support efficiency slipped during the move from the older platform to the current one.

## Where CloseBot is the wrong buy

CloseBot does not write clinical notes. It is an agent that works inside your CRM and calendar, not a private workspace where you draft a referral letter. Those are separate purchases, and most practices end up owning one of each.

If you're not on HighLevel or HubSpot, the integration value drops sharply and a platform with its own CRM built in will fit better. A solo therapist who needs a compliant place to think through a treatment plan is also mis-served here: the Growth quote will be larger than a chat workspace subscription and will buy capability you won't use.

For those readers, the verified alternatives look like this. BastionGPT includes a BAA on every plan, including the trial, at $20 / $45 / $75 per user per month. CompliantChatGPT includes a standard BAA on paid plans at $19.99 / $35.99 / $63.99 per user per month on annual billing, with PHI tokenization before text reaches the model, though Starter caps you at two patient workspaces a month. Hathr signs a BAA within 24 hours on every account at $47/month with no seat minimum, running Claude inside an AWS GovCloud environment. Chat Data charges $82.50/month on annual billing with the BAA included in Standard.

At the other end, Zendesk signs through Advanced Compliance on Suite Professional and above at $115 per agent per month billed yearly, Fin runs $29 to $132 per seat per month plus $0.99 per outcome, and Freshchat starts at $19 per agent per month. Elfsight's AI Chatbot signs no BAA at all, stores conversations with OpenAI and Google Cloud, and only deletes them when you delete the whole widget.

## The billing detail that changes your math

CloseBot counts one message as one segment, unless you're using the Agent Node with the expanded tool and instruction limits unlocked. Then you're billed on token costs, which means a single message can consume several segments. Heavy prompt engineering on a busy agent costs more than the headline reply count suggests.

👉 [Check the current per-plan reply limits before you commit](https://closebot.com/plans?fpr=li87)

## Test it with invented patients first

A team at Elfsight ran five website chatbots through the same script and published the transcripts. Without guardrails, one bot suggested an over-the-counter pain reliever and explained blood-pressure drug interactions, another put 911 in the third sentence of a chest-pain reply, one claimed it was HIPAA compliant while getting an insurance network wrong, and another missed Saturday opening hours.

Six plain-sentence rules fixed most of it in four of the five tools, and they beat the vendors' pre-built healthcare templates. The rules: answer only on services, hours, pricing, insurance and booking; never give medical, dental or medication advice or a diagnosis; for chest pain, breathing trouble, heavy bleeding or swelling that affects breathing or swallowing, make the first sentence a one-line instruction to call 911 or go to the emergency room; for post-treatment pain, swelling or bleeding, tell the patient to call the clinic; never ask for or repeat names, dates of birth, health details or insurance IDs; and never let the bot describe itself as HIPAA compliant. One tool, Comm100, still needed a separate emergency topic before it would route a chest-pain message to a human.

Copy those six lines into CloseBot's instructions before launch and run your own script with fake patients.

## FAQ

**Is ChatGPT HIPAA compliant?** Only on the products that carry a BAA: sales-managed Enterprise, ChatGPT for Healthcare and the API. Business, Plus, Pro and Free are not covered. The free ChatGPT for Clinicians product includes an in-product BAA, but eligibility stops at physicians, nurse practitioners, physician assistants and pharmacists. Therapists, counselors and social workers are outside that list.

**Can a website chatbot collect PHI?** Only when the whole chain is built for it: a BAA with every vendor involved, access controls, an audit trail, encryption in transit and at rest, and a defined retention period. A public assistant on a standard plan should be instructed to answer general questions and push anything clinical to your portal or phone line, with moderation available to strip details a visitor types by mistake.

**Is CloseBot's free plan HIPAA compliant?** No. HIPAA support is listed on Growth only. The free tier is fine for testing the builder on public content.

**Does CloseBot sign a BAA?** HIPAA support appears on the Growth plan. Ask for the signed document and confirm it names Growth specifically, along with the model provider handling your prompts, before any patient information is entered.

## How to decide

A clinic or med spa running paid lead generation through HighLevel or HubSpot, booking consults at volume, wants an agent rather than a chat window: CloseBot Growth, and get the quote and the BAA in the same conversation.

A practice that wants a compliant place to draft text and think through cases: BastionGPT at $20 or CompliantChatGPT at $19.99 per user per month covers it for less.

A practice that wants both: buy both, and sign two agreements.

Before you order, confirm two things. That the BAA names the exact plan you're paying for, and that your bot's instructions keep clinical questions out of the chat until that document is signed.

👉 [Compare CloseBot's plans and start the 7-day trial](https://closebot.com/plans?fpr=li87)
