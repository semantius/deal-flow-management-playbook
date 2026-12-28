---
name: deal-flow-management-playbook
description: >-
  Build a free Deal Flow Management module on Semantius. Use for requests to
  build a Deal Flow Management, investment pipeline, deal tracking or venture
  capital CRM system, in any wording. Typical entities: Deals, Companies,
  Contacts, Interactions, Interaction Participants, Investment Decisions, Deal
  Team Members, Diligence Items, Offers, NDAs, Company Financials, Deal
  Contacts, Target List Companies, Target Lists. Agent-first system of record:
  entities, relationships, roles, permissions, rules and business logic, from
  a data model driven by metadata.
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

- Deal pipeline. Entities: Deals, Companies. Enums: Deal Source, Deal Stage,
  Deal Type, Industry, Pass Reason.
- Contacts. Entities: Contacts, Companies. Enums: Contact Type.
- Interactions. Entities: Interactions, Companies, Contacts, Interaction
  Participants. Enums: Interaction Type.

**Common:**

- Investment decisions. Entities: Investment Decisions.
- Deal team. Entities: Deal Team Members. Enums: Deal Team Role.
- Due diligence. Entities: Diligence Items. Enums: Diligence Area.
- Offers. Entities: Offers. Enums: Offer Type.
- NDAs. Entities: NDAs, Companies.
- Company financials. Entities: Company Financials, Companies.
- Deal contacts. Entities: Deal Contacts, Contacts. Enums: Deal Contact
  Role.
- Target lists. Entities: Target List Companies, Target Lists, Companies.
  Enums: Industry.

**Also available:**

- Diligence templates. Entities: Diligence Template Items, Diligence
  Templates, Diligence Items. Enums: Diligence Area.
- Co-investors. Entities: Deal Co-Investors, Companies. Enums: Participant
  Role.
- Deal updates. Entities: Deal Updates.
- Fund allocations. Entities: Fund Allocations, Funds.
- Relationship coverage. Entities: Coverage Assignments, Companies,
  Contacts.
- Deal scoring. Entities: Deal Scores, Scorecard Criteria.
- Diligence findings. Entities: Diligence Findings. Enums: Diligence Area.
- Outside advisors. Entities: Advisor Engagements, Companies. Enums: Advisor
  Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Closing checklist. Entities: Closing Items.
- Compliance checks. Entities: Companies, Compliance Checks, Contacts.
- Committee meetings. Entities: Agenda Items, Committee Meetings,
  Investment Decisions.
- Committee votes. Entities: Committee Members, Committee Votes,
  Investment Decisions.
- Investment theses. Entities: Investment Theses.
- Separate pipelines. Entities: Pipeline Stages, Pipelines.
- Valuations. Entities: Valuations.
- Funding rounds. Entities: Funding Rounds.
- Deal expenses. Entities: Deal Expenses.
- Deal submissions. Entities: Companies, Contacts, Deal Submissions.
- Decision conditions. Entities: Decision Conditions, Investment
  Decisions.
- Introductions. Entities: Contacts, Introductions.
- Relationships. Entities: Contacts, Relationships.
- Cap tables. Entities: Cap Table Entries.
- Regulatory filings. Entities: Regulatory Filings.
- Conflict checks. Entities: Conflict Checks.
- Contact job history. Entities: Companies, Contact Positions, Contacts.
- Restricted list. Entities: Companies, Restricted List Entries.
- Comparable transactions. Entities: Comparable Transactions.
- Deal financing. Entities: Companies, Lender Proposals.
- Reference calls. Entities: Contacts, Reference Calls.
- Stage requirements. Entities: Deal Requirement Checks, Stage
  Requirements.
- Email campaigns. Entities: Campaign Recipients, Contacts, Email
  Campaigns.
- Conferences. Entities: Conference Attendees, Conferences, Contacts.
- Scorecard templates. Entities: Deal Scores, Scorecard Criteria,
  Scorecard Template Criteria, Scorecard Templates.
- Synergy estimates. Entities: Synergy Estimates.
- Wire approvals. Entities: Wire Approvals.
- Founder demographic surveys. Entities: Founder Survey Responses.
- Reviewer scorecards. Entities: Deal Scorecards, Deal Scores, Scorecard
  Criteria.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Portfolio monitoring (Companies, Contacts, Funds)
- Fundraising and investor relations (Companies, Contacts, Funds)
- Fund accounting (Companies, Funds)
- Virtual data rooms
- Marketing

Similar products: 4Degrees, Affinity, Intapp DealCloud, Altvia, Dynamo
Software, Edda, Zapflow, Midaxo.

**Notes (modeling facts the build applies):**

- Companies records whether the firm holds confidential information about
  the company, with start and end date (insider trading law).
- Companies and Contacts record the date and result of the sanctions check
  (sanctions law).
- Deals records which government filings it needs and the date from which it
  may close (merger control and foreign investment law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Email and calendar sync (Contacts, Interactions): Bring emails and
  meetings from the team's mailboxes and calendars in as interactions and
  contacts.
- Company data enrichment (Companies, Contacts): Fill in company facts and
  funding from an outside data provider.
- Bulk email sending (Campaign Recipients, Email Campaigns): Send a
  campaign to many contacts through an email service and bring back
  deliveries and opens.
- Web form for pitches (Deal Submissions): Take in submissions from
  founders through a form on the public website.
- Meeting transcription (Interactions): Record or take over the transcript
  of a meeting and save a summary with the interaction.
- Pitch deck reading (Companies, Deals): Read a pitch deck or an email and
  fill in the company and deal facts from it.
- Relationship strength scoring (Contacts, Interactions): Calculate on a
  schedule how well each colleague knows a contact from emails and meetings.
- Document storage connection (Deals): Connect each deal with its folder
  in a document storage service.
- Deal capture from the inbox or browser (Companies, Deals): Create a deal
  from an email or a web page with an add-in.
- Electronic signature (NDAs): Send agreements to a signature service and
  bring the signed status back.
- Closed deal transfer (Deals, Fund Allocations): Send closed deals and
  allocations to the portfolio or fund accounting system.
- Pass messages to companies (Contacts, Deals): Write and send a message
  to the company when a deal is passed on.
- Sanctions list screening (Compliance Checks): Check companies and people
  against sanctions lists through a screening service.
- Data room sync (Diligence Items): Exchange documents and request status
  with a virtual data room.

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
   Closing checklist, Compliance checks, Committee meetings, Committee
   votes, Investment theses and 24 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Investment decisions, Deal team,
   Due diligence, Offers, NDAs, Company financials, Deal contacts, Target
   lists), and apply any feature choices already named in the request. Also
   available features (Diligence templates, Co-investors, Deal updates, Fund
   allocations, Relationship coverage, Deal scoring, Diligence findings,
   Outside advisors) are included only when the request or questionnaire
   chooses them.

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

   Before that response, write
   `deal-flow-management-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
