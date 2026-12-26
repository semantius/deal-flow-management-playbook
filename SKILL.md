---
name: deal-flow-management-playbook
description: >-
  Build a free Deal Flow Management module on Semantius. Use for requests to
  build a Deal Flow Management, investment pipeline, deal tracking or venture
  capital CRM system, in any wording. Typical entities: Company, Deal,
  Contact, Interaction, Interaction Participant, Deal Referral, Deal Team
  Member, Tag, Deal Contact, Target List, Target List Entry, Fund, Investment.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# Deal Flow Management Playbook

Build a Deal Flow Management module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Deal pipeline. Entities: Company, Deal. Enums: Company Type, Deal Source,
  Deal Stage, Deal Type, Industry, Pass Reason.
- Contact management. Entities: Contact. Enums: Company Type.
- Meeting and call log. Entities: Interaction, Contact, Interaction
  Participant. Enums: Interaction Type.

**Common:**

- Deal source tracking. Entities: Contact, Deal Referral. Enums: Deal
  Source.
- Deal teams. Entities: Deal Team Member. Enums: Deal Team Role.
- Tags for companies and deals. Entities: Tag.
- Contact roles on deals. Entities: Deal Contact, Contact. Enums: Deal
  Contact Role.
- Target lists. Entities: Target List, Target List Entry.
- Deals by fund. Entities: Fund.
- Closed investments. Entities: Investment. Enums: Security Type.

**Also available:**

- Due diligence tracking. Entities: Diligence Item. Enums: Diligence Area.
- Investment committee decisions. Entities: Committee Decision. Enums:
  Decision Body.
- Offers and term sheets. Entities: Offer. Enums: Offer Type.
- Company financials. Entities: Company Financial Period.
- Deal milestones. Entities: Deal Milestone.
- NDA tracking. Entities: Non-Disclosure Agreement.
- Separate pipelines. Entities: Pipeline. Enums: Deal Stage.
- Intermediary coverage. Entities: Coverage Assignment, Contact. Enums:
  Company Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Relationship mapping. Entities: Contact, Contact Relationship.
- Co-investors. Entities: Deal Co-Investor.
- Conferences and events. Entities: Contact, Event, Event Attendee.
- Diligence templates. Entities: Diligence Item, Diligence Template,
  Diligence Template Item.
- Funding history. Entities: Funding Round, Round Investor.
- Deal scoring. Entities: Deal Score, Scoring Criterion.
- Investment theses. Entities: Investment Thesis.
- Closing checklist. Entities: Closing Item.
- Committee meetings. Entities: Committee Agenda Item, Committee Meeting.
- Fund allocation. Entities: Fund, Fund Allocation.
- Inbound deal submissions. Entities: Deal Submission.
- Valuations. Entities: Valuation.
- Comparable transactions. Entities: Comparable Transaction.
- Contact career history. Entities: Contact, Contact Position.
- Information requests. Entities: Information Request.
- Outside advisers. Entities: Adviser Engagement.
- Deal financing. Entities: Financing Proposal.
- Diligence findings. Entities: Diligence Finding.
- Staged investments. Entities: Investment Tranche.
- Approval conditions. Entities: Approval Condition, Committee Decision.
- Background and sanctions checks. Entities: Background Check, Contact.
- Committee voting. Entities: Committee Decision, Committee Member,
  Committee Vote.
- Deal costs. Entities: Deal Expense.
- Restricted list. Entities: Restricted List Entry.
- Regulatory filings. Entities: Regulatory Filing.
- Founder diversity survey. Entities: Founder Survey Response.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Portfolio Monitoring (Company, Contact, Fund)
- Fundraising and Investor Relations (Company, Contact, Fund)
- Fund Accounting (Company, Fund)
- Virtual Data Room
- Email Marketing
- Market Data
- Sell-Side Advisory

Similar products: 4Degrees, Affinity, Dynamo Software, Intapp DealCloud,
Edda, Altvia, Zapflow, Navatar.

**Notes (modeling facts the build applies):**

- Deal records which government filing it needs, the filing date and the end
  of the waiting period (merger control and foreign investment law).
- Company records whether it is restricted because of confidential
  information, with reason and dates (Investment Advisers Act).
- Company and Contact record the date and result of the sanctions check
  (sanctions law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `deal-flow-management` ("Deal Flow Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Relationship mapping, Co-investors, Conferences and events, Diligence
   templates, Funding history and 21 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Deal source tracking, Deal teams,
   Tags for companies and deals, Contact roles on deals, Target lists, Deals
   by fund, Closed investments), and apply any feature choices already named
   in the request. Also available features (Due diligence tracking,
   Investment committee decisions, Offers and term sheets, Company
   financials, Deal milestones, NDA tracking, Separate pipelines,
   Intermediary coverage) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Deal Flow Management" with slug `deal-flow-management`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
