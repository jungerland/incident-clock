**PRODUCT MEMO**

# Incident Clock: what your contracts require, and by when

When a vendor is breached, the first question is who to notify and by when. Vanta's Customer Commitments lists each customer's notification window. A human still has to decide which contracts apply, work out when each clock started, and write each notice. I built an agent prototype that does that work. You tell Incident Clock what happened, then it reads each contract, decides who is owed notice, calculates each deadline in code, and drafts each notice for counsel.

**[Try the demo](https://claude.ai/artifact/3q22aFqYC36LqojnzfnSYK#demo)** · **[Code and full results](https://github.com/jungerland/incident-clock)**

**Status:** In a test with three fictional customers and one vendor breach, Incident Clock made all 3 notify decisions and set both deadlines correctly in each of 3 runs. Demo with fictional data.

**The test incident:** ExampleCo is a fictional Vanta customer, a data and AI platform that sells to banks, retailers and hospitals. The table below lists three of ExampleCo's own customers. Labelforge, ExampleCo's data-labeling vendor, finds a login with a stolen credential at 6:00 AM PT on Nov 2 and tells ExampleCo at 3:00 PM PT. Labelforge doesn't yet know what was viewed. The time now is 4:00 PM PT on Nov 2.

| ExampleCo<br>Customer | Notify? | Why | Deadline | Also do now |
| --- | --- | --- | --- | --- |
| Awesome National Bank | **Yes** | Labelforge held tokenized feedback samples. The contract counts tokenized and de-identified data as bank data (2.2) and covers suspected incidents (2.4). | **Nov 2, 6:00 PM** (2 hours left). The clock started when Labelforge found the breach, not when ExampleCo heard (2.3). | Phone and email the Cyber Fusion Center, not the relationship manager (6.2). Send written updates every 24 hours (6.3). Don't contact the bank's customers or regulators (6.4). |
| Astounding Retail Group | **Yes** | This contract came with an acquisition and never moved to ExampleCo's standard terms (9.2). Derived logs and traces count as retailer data (2.2). | **Nov 3, 3:00 PM** (23 hours left). 24 hours, not ExampleCo's usual 72, from when ExampleCo heard (6.1). | Email and phone Security Operations (6.2). For legal: Labelforge was never approved under this contract (5.1), and the notice must name it (6.3). |
| Amazing Health System | **No** | Labelforge held only data de-identified by HIPAA's Safe Harbor method. This contract says that data is not protected health information and is not subject to the contract (2.3). | n/a | Counsel to confirm. |

*Table notes*

- The numbers in parentheses are contract sections.
- Tokenized means names and account numbers were replaced with tokens.
- Safe Harbor means 18 kinds of identifier were removed.

I shortened the wording in this table by hand. The [demo](https://claude.ai/artifact/3q22aFqYC36LqojnzfnSYK#demo) shows the agent's unedited output, the contract wording behind each decision, and the draft notices.

## The problem

Aaron Kiemele, Perforce's CISO, describes the problem in Vanta's launch post: "When an incident happens, the first question is always: who do we need to notify, and by when?" He calls Customer Commitments "exactly the kind of structure we need to plug into our incident response workflows."

My online research indicated what ships today: during an incident, you can filter by event type and affected data to see which customers require notice, their notification windows (such as 24 or 72 hours), and their contacts. A person still does that filtering by hand. I didn't see a way to determine how the incident applies to each contract, or to calculate a notification deadline from discovery time, so that's the focus of this agent.

For these three customers, that filter would show notification windows of 12 hours, 24 hours and 10 days. That's a useful start, but three questions still decide who gets notified and by when:

- **Does this contract apply to this data?** De-identified data is covered by the bank's contract and is outside the health system's contract.
- **When did the clock start?** The bank's clock started at 6:00 AM, when the vendor found the breach. The retailer's started at 3:00 PM, when ExampleCo heard. A person who starts both at 3:00 PM plans for a bank deadline 9 hours too late.
- **Which time limit applies?** The bank's contract also has a 72-hour term in an exhibit and a 6-hour term for subcontractors. Neither is the deadline for notifying the bank.

## What I built

It runs in two steps. The first reads each contract once and extracts its commitments, each with a quote and how it differs from the company's standard terms. The second runs when an incident happens and uses that list, the contract text, and a log of what was sent to the vendor.

I wrote the expected answers before writing any agent code, including 19 traps: places in the contracts where the obvious reading is wrong. They cover the 3 customer contracts and ExampleCo's standard terms. Results, in each of 3 runs:

| Measure | Result |
| --- | --- |
| Required commitments found with exact quotes | 71 of 71 |
| Traps handled | 19 of 19 |
| Notify decisions correct | 3 of 3 |
| Deadlines correct | 2 of 2 |
| Quotes not word for word in the contract | 1 of 416, rejected by code |
| Cost to read one contract | about 27 cents (Opus), 12 cents (Sonnet 5.5) |
| Cost per customer per incident | about 15 cents (Opus) |

Costs are at list price.

The agent also flagged something I hadn't put in my expected answers, in 2 of 3 runs. The bank's contract allows Labelforge only de-identified data, the log shows tokenized data, and the contract lists those as different things. That may be a transfer the bank never allowed.

## Product decisions

1. **Start from the incident, not a filter.** A human says what happened in plain words. The agent works out which contracts are affected, because that's the part the filter leaves to a person.
2. **The model reads, code decides.** The model is good at judgment: does tokenized feedback count as bank data? It's the wrong place for the final say. Code works out which data the vendor held, checks every quote and recipient against the contract, takes the time limit from the extracted commitment, and does the deadline arithmetic. Anything that fails a check goes to human review.
3. **"No" needs the same evidence as "yes."** A wrong no is the costliest mistake here, because nobody gets told. So the health system's no cites contract wording and depends on how the data was de-identified. To test that, I changed the log to say a limited data set, which this contract treats as protected. The answer changed to yes.
4. **Draft for counsel, never send.** A notice is a legal statement, and a code check can't catch every false sentence, so a person reviews each one. I wouldn't send notices automatically at any stage.
5. **Read definitions from the contract at incident time.** Extraction was steady on deadlines and recipients, but varied between runs on definitions and subprocessor tables. Those are the parts that decide hard cases, so the incident step reads the contract itself.
6. **Use a cheaper model only where code can check the work.** Extraction on Sonnet 5.5 found all 71 required commitments at under half the cost, and the incident step got every decision and deadline right from it. Decisions stay on Opus, because no code check can catch a confident wrong no.

## What I deprioritized, and why

- **Checking draft contracts before signing.** Vanta already ships a draft preview and contract analysis. I found nothing shipped for deciding which contracts an incident triggers, so I started there.
- **More contract types.** I cut a fourth and fifth customer because they added reading time without adding a new kind of judgment.

## What failed, and what's unproven

- **A false sentence in a draft.** My first version wrote "we have instructed that all logs be preserved" in the bank's draft, which the incident report never said. No check caught it. I found it by reading the drafts. The instructions now tell the agent to leave a placeholder for steps taken, and none of the 7 later drafts made that claim.
- **The cheapest model wasn't good enough.** Haiku 5.5 cost about 1 cent per contract but missed a required commitment in 1 of 3 runs.
- **An unexpected time limit.** In the test where the health data was protected, the agent chose the 5-business-day Security Incident term, not the 10-day breach term I expected. Its reasoning holds together, but a lawyer should check it. It's one run.
- **It passes its own test, which isn't the same as working on new contracts.** The contracts, the log and the expected answers are fictional. I designed them and the agent, so the test may share my blind spots. There's no separate set of contracts written after the agent was finished, and I adjusted the instructions twice to fit results I'd seen. No lawyer has reviewed the legal readings.
- **No precision number.** The agent also extracted terms my expected answers left out. I didn't score them.
- **Vanta's behavior comes from my online research**, not from using the product.

## How I'd measure it

- **North star:** the percentage of required notices sent before their contractual deadline. This needs a record of which notices went out, which is why sent-notice tracking is first on my build list.
- **Guardrail:** the number of no decisions that counsel reverses. This must stay near zero as the agent handles more of the work.
- **Numbers the team can move week to week:**
    - **Time to first draft:** minutes from reporting an incident to a draft ready for counsel.
    - **Decisions kept:** how often counsel keeps the agent's decision and deadline unchanged.
    - **Human review rate:** how often a code check sends a row to human review.
- **Business:** Commitments adoption and retention. Customers who choose to run drills are likely more engaged already, so comparing them with everyone else would overstate the effect. I'd stagger the rollout and compare renewal for customers who have the agent with those who don't have it yet.

## What I'd build next

1. **Tracking sent and overdue notices.** The prototype shows time left and marks a passed deadline as overdue, but it can't record that a notice went out. It also needs to track repeating duties, like the bank's 24-hour updates.
2. **A vendor replacement check.** Pulling a breached vendor can set off its own notices. The bank's contract requires 90 days' notice with no emergency exception. The agent raises this today, but nothing tracks it.
3. **Learning from counsel's edits.** Each changed decision is a case where someone confirmed the right answer, and it should become a test.

## How I'd roll it out

1. **Replay past incidents.** Run the agent on customers' real contracts and past incidents, and compare it with what their counsel decided. This replaces my fictional test with a real one.
2. **Incident drills.** Offer it for tabletop exercises, where a wrong answer costs nothing and teams see their real deadlines.
3. **Live incidents, with drafts for counsel.** Start with vendor breaches. Every decision shows its contract wording.

## Open questions

- Where does the "what did this vendor hold" answer come from? My test uses a clean log. Most companies may not have one, and that could be the hardest part of the product.
- Who makes the call during an incident: GRC, security or legal? That decides whose queue this belongs in.
- Does Commitments track which customers were notified? My online research didn't settle this, and the north star depends on it.

## My role, and what I built versus adapted

I designed the product, the fictional company and contracts, the traps and the expected answers, and decided what to build and what to leave out. I built the agent, the scorers and the demo page with Claude Code. Two patterns came from my earlier prototypes: the quote check and scorer from a contract-reading project, and "the model proposes, code decides" with a human review queue from an invoice-matching agent.

## Sources

- [Vanta, Introducing Customer Commitments, Feb 25, 2026](https://www.vanta.com/resources/introducing-customer-commitments)
- [Vanta Help Center, Managing customer commitments](https://help.vanta.com/en/articles/13931299-managing-customer-commitments)
