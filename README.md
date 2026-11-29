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
