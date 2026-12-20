Roost

An autonomous office-search and email-negotiation agent.

Roost helps companies find office spaces that fit their requirements, rank available options, and handle landlord conversations over email. It combines a web dashboard, a listings and scoring service, and a negotiation orchestrator with explicit financial guardrails.

<p align="center">
  <a href="https://roost-web-lemon.vercel.app">Live Demo</a> ·
  <a href="https://github.com/Siddh68/roost">Source Code</a>
</p>

Project status: Prototype / active development. The current repository includes a web application and an email-based negotiation workflow. Listing data is seeded demo data, not a live commercial property feed. Configure your own Google and Supabase credentials before running the application.

⸻

What Roost Does

1. Understands office requirements — captures team size, monthly budget, preferred location, and required amenities.
2. Finds and ranks office spaces — evaluates listings against a company profile and generates explainable scores.
3. Starts landlord conversations — sends outreach emails to selected listing contacts through Gmail.
4. Handles replies — monitors the email threads it started, interprets responses, and negotiates according to predefined policies.
5. Tracks deals — presents negotiation activity, status, and outcomes through a web dashboard.

Key Features

* Explainable listing scores: cost efficiency (45%), metro/commute proximity (30%), and amenity fit (25%).
* Autonomous email workflow: outreach, inbox polling, reply classification, counter-offers, and negotiation transcripts.
* Local machine-learning models: a Naive Bayes tone classifier and an online-updated concession-sizing model run inside the orchestrator. No LLM API key is required for the negotiation path.
* Financial guardrails: budget ceilings, price-floor checks, and negotiation limits are enforced by deterministic policy code.
* Deal lifecycle management: handles accepted, rejected, and stalled negotiations, including withdrawal of competing negotiations.
* Web dashboard: company intake, search results, shortlist, negotiation details, history, activity, and admin views.

How the Negotiation Engine Works

Roost separates learned behaviour from financial limits:

* A tone classifier helps interpret landlord replies.
* A concession model estimates how much of the remaining price gap to negotiate.
* Deterministic policy code enforces budget limits, price-floor checks, and round limits.
* Important classifications and decisions are recorded for inspection.

The models can influence how a reply is interpreted and how much to concede within the permitted range. They cannot override the financial guardrails.

Read the ML negotiation model documentation for more detail.

Architecture

The application is organized as an npm-workspaces monorepo inside the Roost/ directory.

Package	Responsibility
packages/web	Next.js web application and dashboard
packages/mcp-server	Listing data, scoring logic, Gmail integration, and MCP tools
packages/orchestrator	Deal state machine, negotiation policy, local ML models, and Prisma data access

Technology stack: TypeScript, Node.js, Next.js, React, Prisma, PostgreSQL (Supabase), Supabase Auth, Gmail API, and Model Context Protocol (MCP).

Live Demo

https://roost-web-lemon.vercel.app

The prototype currently uses seeded listing data. Sample listings, scores, and savings should not be interpreted as live market research or guaranteed commercial outcomes.

⸻

Getting Started

Prerequisites

* Node.js (current LTS recommended)
* npm
* A Supabase project with PostgreSQL and Authentication configured
* Google Cloud OAuth credentials with the Gmail API enabled, if you want to run email outreach and reply handling

1. Clone the Repository

git clone https://github.com/Siddh68/roost.git
cd roost/Roost

The application source and npm workspace root are inside the Roost/ subdirectory.

2. Install Dependencies

npm install

3. Configure Environment Variables

Create your local environment file:

cp .env.example .env

Configure the required values:

Variable group	Purpose
DATABASE_URL, DIRECT_URL	Supabase PostgreSQL connections
NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY	Supabase client and authentication
ADMIN_EMAILS	Comma-separated email addresses assigned the admin role
GMAIL_AGENT_*	OAuth credentials and mailbox identity used by Roost
GMAIL_LANDLORD_*	Separate mailbox credentials used by the test/demo landlord side

Security: Never commit your real .env file, OAuth client secrets, refresh tokens, database passwords, or service-role keys. Use .env.example as a template only.

4. Prepare the Database

After configuring your database connection:

npm run prisma:migrate --workspace=packages/orchestrator

To regenerate the Prisma client manually:

npm run prisma:generate --workspace=packages/orchestrator

5. Start the Web Application

npm run dev --workspace=packages/web

Open the local URL printed by Next.js, normally:

http://localhost:3000

6. Generate Seed Listings (Optional)

The prototype includes seeded listing data for Bengaluru.

npm run gen:seed --workspace=packages/mcp-server

Review the seed-generation script and environment example before running it, particularly if generating records with contact details.

⸻

Useful Development Commands

Run these commands from the Roost/ directory.

Command	Description
npm run dev --workspace=packages/web	Start the Next.js development server
npm run build --workspace=packages/web	Build the web application
npm run build --workspace=packages/mcp-server	Build the MCP/listings package
npm run build --workspace=packages/orchestrator	Build the negotiation orchestrator
npm run score:cli --workspace=packages/mcp-server	Run the listing-scoring CLI
npm run demo --workspace=packages/orchestrator -- --fresh	Run the orchestrator demo workflow
npm run outreach --workspace=packages/orchestrator	Start the outreach workflow
npm run poll --workspace=packages/orchestrator	Run the email polling workflow
npm run landlord-responder --workspace=packages/orchestrator	Run the local test/demo landlord responder
npm run prisma:studio --workspace=packages/orchestrator	Open Prisma Studio

Email-related commands require valid Gmail OAuth configuration. The landlord auto-responder is test/demo infrastructure, not a second product agent.

Security and Responsible Use

* Use a dedicated test mailbox when experimenting with email sending.
* Verify the budget, price floor, recipient list, and negotiation limits before enabling live outreach.
* Roost operates within negotiation threads created by its outreach workflow.
* Do not use the prototype as a substitute for human review of lease terms, legal documents, or binding commitments.
* Never publish credentials, private emails, personal information, or real negotiation transcripts.

Current Scope and Limitations

* Listing records are seeded prototype data, not a continuously synchronized property marketplace.
* The current geographic seed dataset focuses on Bengaluru.
* Email is the implemented negotiation channel. Voice calling and broader production integrations are roadmap ideas, not current capabilities.
* Roost is a prototype and is not represented as a production-ready commercial leasing service.

For more information, see:

* Product Requirements
* Technical Build Specification
* Completion Status
* ML Negotiation Model

Contributing

Issues and pull requests are welcome.

1. Open an issue describing the bug, question, or proposed change.
2. Explain the reasoning behind code changes and include tests or reproduction steps where practical.
3. Never include credentials, private emails, personal data, or real negotiation transcripts in issues or pull requests.

Please keep contributions aligned with the project’s core principles: explainable decisions, bounded autonomous behaviour, and deterministic financial guardrails.

License

Roost is released under the MIT License.

⸻

Built and maintained by Siddh Jain.
