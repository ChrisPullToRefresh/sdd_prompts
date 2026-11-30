# Prompts

## Introduction to Claude Code: Coding with Prompts

### Creating the first runnable version

```
App that records the movement of garbage in and out of a processing facility. When feedstock moves into a facility,
we record the weight in kilograms of the feedstock and the name of the feedstock producer. We can also record when
processed feedstock leaves the facility to go to a sequestration site - we record the weight of the processed
arbage and the name of the sequestration site. Feedstock producers and sequestration sites are selected from
dropdown lists when recording weights. There are separate pages for creating new feedstock producers and
sequestration sites. We require crud functionality for both the feedstock producers and the sequestration sites.
```

## The Constitution

### User stories

#### Contents of VISION.md
```
A web app that records the movement of garbage in and out of a processing facility.
- When feedstock moves into a facility, we record the weight in kilograms of the feedstock and the name of the feedstock producer.
- We record when processed feedstock leaves the facility to go to a sequestration site - we record the weight of the processed garbage and the name of the sequestration site.
- Feedstock producers and sequestration sites are selected from dropdown lists when recording weights.
- There are separate CRUD pages for new feedstock producers and sequestration sites.
- This is a Next.js app using TypeScript and Tailwind.
- Use shadcn/ui for all components, Follow a clean, minimal aesthetic with consistent spacing, a neutral color palette, and generous whitespace.
- Use Tailwind's default type scale, rounded corners, and subtle shadows.
- Never write raw CSS files.
- Ask me to pick a single accent color and a font from Google Fonts up front, so it feels intentional.

Notes:
- Arin (CEO) says this must be a mobile friendly app, since data entry will be done in the field. But data analysis will be done on desktop primarily.
- Post version 1.0, we want to integrate this with an IoT framework to avoid manually entering weights. Viam?
```

### Design the create-constitution skill
```
Create a skill named create-constitution

Bootstrap a project's constitution - specs/mission.md, specs/tech-stack.nd, and specs/roadmap.nd - seeded from VISION.md. Together these three files ARE the constitution; there is no separate CONSTITUTION.md file. Use only when called directly.

Always confirm scope with AskUserQuestion before writing each file rather than inventing details that VISION.nd doesn't state. Testing tools and CI/CD are mandatory dimensions of tech-stack.md and roadmap.md, asked about even when VISION.md is silent on them.

CI/CD - confirm default of GitHub Actions

Never commit directly to main. Interview the user about their desired workflow for feature branches and pull requests.
```

```
edit the create constitution skill:
break roadmap.md into small phases leading up to the first versior
```

## Feature Specification

### Create the feature-specification skill

```
Create a skill named feature-spec that scaffolds the spec for the next unstarted phase on the roadnap
- Read spec/roadmap.md, spec/mission.md, and spec/tech-stack.md
- Asks exactly three grouped questions (scope, key decisions, validation) via AskUserQuestion before writing anything
- Creates a branch and specs/YYYY-MM-DD-feature-name/(requirements, plan, validation).md, ensures every feature task pairs with a test task, commits, pushes, and opens a draft PR gated on the project's GitHub
Actions CI checks. Use only when called directly.
```
## Feature Implementation

### Create the feature-implementation skill

```
Create a skill named feature-implement:

- Implements the phase from the active spec's plan.md, honoring requirement.md's scope/decisions and verifying against validation.md before reporting the phase done.
- Use only when called directly (e.g., "run feature-implement", "/feature-implement")
```

## Advanced Feature Implementation

### Align and Critique

```
Create a skill called align:
Audit the constitution docs (mission.md, tech-stack.md, roadmap.md) and every feature-spec under spec/ for
contradictions, stale claims, and scope drift. Use AskUserQuestion to resolve any issues that arise. Use
only when called directly.
```
```
create a skill called critique that detects deviation from industry best practices
```

## Iteration, Replanning, and Validation

### Prepare for Version 0.2

### Contents of v01feedback.md

```
Hey Chris,

Wow, love that the essentials are in place so fast.

Yes, this is all the core essential functionality, and everything worked for me.

I was able to create feedstock suppliers and sequestration sites and log kg of garbage for both. I was also able to see everything I had logged in the transactions list and filter the transactions list, which was a nice touch but may need to be tucked away a little more to not distract from the primary weight logging feature.

So let’s do these features next so we can get this into production and stop using spreadsheets:

When I archive a sequestration site, we need the kg logged to also get archived and disappear from the logs and per-site totals. Also, archive is a nice feature, but let’s also have delete, which will fully eliminate any record from the database. While we are still testing, that hard delete is useful to get rid of all the test data.
Let’s install mobile-friendly up and down arrows. Two up arrows that give +1 kg and +1/10th of a kg, and two down arrows that give -1 kg and -1/10th of a kg. Large buttons so that the staff can easily click through their PPE gloves and so they don’t need to be typing in tiny numbers.
Default the web app to the logging screen rather than the transaction list. And don’t make us pick the feedstock supplier over and over again. If the last one was Supplier A, the next one should default to Supplier A. Same with sequestration sites.
Every time it says “producers,” change that to “feedstock suppliers.”
The tabs for “feedstock suppliers” and “sequestration sites” are good, but let’s combine the other 2 tabs into one view called “logging,” and make that the default view of the web app. A dropdown picker will select between “incoming” and “outgoing,” and the transactions will appear below a line that separates the data entry area from the list of transactions below it. This way, at a glance, we can see our recent transactions, giving us greater assurance they happened. And what about the transaction filters? Let’s put them all in a filter popup. Since we rarely need to filter, defaulting to reverse chronological order is more useful than having front-and-center filters.
Let’s add timestamps and transaction IDs to each recording as well, plus a download button to download each transaction itself for auditing purposes.
On the feedstock suppliers tab, display 3 metrics next to each supplier: today’s total, total for the last calendar month, and total since the first of this month.
Let any one of those 3 metrics be the sorting factor for the list, defaulting to “total since 1st of month.” This way, the most active sites and feedstock suppliers cling to the top of our view.
Once that’s in place, we’ll be able to manually create invoices from this tool by looking at last month’s totals, maintain a handle on our monthly performance, and have a good, easy-to-use data entry dashboard.

Eventually, let’s evolve this to take the load cell data from our IoT device. And to automatically build an invoice complete with transaction log reports and add audit photos to every logged weight. This will allow for a single-click end-of-month process and enable payment logging so we can track earnings and collections. I also imagine we can add logins so suppliers and sequestration sites can access this portal and see their own totals and balances due. They would see a stripped-down view showing only their transaction history for auditing purposes, without the ability to log data or see others’ information.

This is coming together really great, and I’m very excited to see it take shape. Let me know when items 1–8 above are ready for review. Of course, we’ll address the future concepts after that.
	

Arin Crumley
```

```
create a new skill plan-new-version that takes a feedback folder as an argument (e.g. specs/vision0.2/) and updates the constitution - specs/ mission.md, specs/tech-stack.md, specs/roadmap-md - to plan the next version.
- Synthesizes the feedback into discrete proposed changes, then walks through them one at a time via AskUserQuestion (never batched), mirroring align's one-finding-one-question discipline.
- Only touches the constitution, not individual spec folders - feature-spec still turns a resulting roadmap phase into an implementable spec.
- Use only when called directly, e.g. "/plan-new-version specs/v2_docs" or "plan the next version from this feedback folder".
```

### SDD with Legacy Projects
```
I am bringing this legacy project into a spec-driven development workflow.
there are no specs yet except for the @specs/vision0.2/
run create-constitution to create the constitution based on the project's existing
code. For the roadmap, refer to @specs/vision0.2/
```
