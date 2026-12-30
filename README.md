# Working with AI agents, with a human in charge

How I organise software delivery when AI agents write most of the changes: who decides what, how a request is written, how the reviewer is tested, and what went wrong.

I am a Scrum Master and Agile Coach, not a developer. These files come from running Regain, a mobile app live on iOS and Android, with about twenty AI agents and automations. The app's code is private. What I share here is the method.

**Case study, with an animated map:** [English](https://getregain.app/en/ai-agents/?s=github) · [Français](https://getregain.app/flotte-agents/?s=github)

## The idea in one picture

```mermaid
flowchart TD
  A[Human sets the priority<br/>and writes a clear request] --> C[Agent checks the request<br/>against the real code]
  C --> D[Agent prepares the change]
  D --> E[Automatic tests, then<br/>an independent review agent]
  E --> G{Risk level}
  G -->|Low| H[Owner approves]
  G -->|Medium| I[Extra tests,<br/>then the owner]
  G -->|High| J[Senior expert]
  H --> K[Release: always<br/>a human decision]
  I --> K
  J --> K
```

## What it produced

| Result | Figure |
|---|---|
| Changes integrated, October to December 2026 | more than 600, across 3 code repositories |
| Share prepared by agents | 87% |
| My own time on development | from 25 to 6 hours a week (my estimate) |
| Median time from proposal to integration, December 2026 | 3.5 hours, on 153 changes to the mobile app. A quarter of them took about 2 days or more |
| Changes where I asked an agent for a correction, 29 November to 29 December 2026 | 21 out of 136 (15%) |

These are the figures of one product with one owner. They show that the setup works here, not what another organisation would get. That is what a pilot is for.

## The files

| File | Use it to |
|---|---|
| [Who decides what](who-decides-what.md) | Agree on what an agent does alone, what a person approves, and what is never delegated |
| [Request template](request-template.md) | Write a request that an agent can act on, or refuse |
| [Review guide](review-guide.md) | Tell a review agent what to look for |
| [Testing a review agent](testing-a-review-agent.md) | Find out what your reviewer misses, before you trust it |
| [Mistakes and lessons](mistakes-and-lessons.md) | Avoid 5 mistakes I made |

## En français

Je suis Scrum Master et Coach Agile. Ce dépôt présente ma méthode pour faire travailler des agents IA sous décision humaine : qui valide quoi, comment écrire une demande, comment tester un agent relecteur, et 5 erreurs dont j'ai tiré une règle. Le code de l'application reste privé. L'[étude de cas](https://getregain.app/flotte-agents/?s=github) est en français.

## About me

Assem Baarir, Senior Agile Coach and AI Delivery Lead, Paris. 6 years with large organisations in pharma, healthcare and telecoms. [LinkedIn](https://www.linkedin.com/in/assem-baarir/)

You can reuse and adapt these files. Please credit the source.
