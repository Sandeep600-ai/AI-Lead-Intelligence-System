<div align="center">

# AI Lead Intelligence System

**An n8n workflow that researches an inbound lead automatically and emails a consultation-ready research report**

![n8n](https://img.shields.io/badge/n8n-Workflow-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Apify](https://img.shields.io/badge/Apify-LinkedIn%20Scraper-00A86B?style=for-the-badge&logo=apify&logoColor=white)
![Tavily](https://img.shields.io/badge/Tavily-Search%20%26%20Crawl-6C47FF?style=for-the-badge)
![Gmail](https://img.shields.io/badge/Gmail-Delivery-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

</div>

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Technologies, Tools, APIs and Integrations](#3-technologies-tools-apis-and-integrations)
4. [Planning and Design Approach](#4-planning-and-design-approach)
5. [Architecture](#5-architecture)
6. [Mermaid Flowchart](#6-mermaid-flowchart)
7. [Complete Workflow Explanation](#7-complete-workflow-explanation)
8. [Node-by-Node Functionality](#8-node-by-node-functionality)
9. [Data Flow and Data Contracts](#9-data-flow-and-data-contracts)
10. [Setup and Configuration](#10-setup-and-configuration)
11. [Execution Instructions](#11-execution-instructions)
12. [Testing](#12-testing)
13. [Outputs](#13-outputs)
14. [Error Handling](#14-error-handling)
15. [Important Technical Notes](#15-important-technical-notes)
16. [Use Cases](#16-use-cases)
17. [Project Summary](#17-project-summary)
18. [Contact](#contact)

---

## 1. Project Overview

**AI Lead Intelligence System** is an n8n workflow built for the business development team of an AI automation agency. When a new lead submits a contact form, the workflow:

1. Collects the lead's **name, email, LinkedIn profile URL and company website**.
2. Runs **three research branches in parallel**:
   - **LinkedIn research.** Scrapes up to 30 recent posts from the lead's LinkedIn profile through an Apify actor.
   - **Company research.** Crawls the company website with Tavily Crawl.
   - **Industry research.** Runs a Tavily web search for the biggest challenges in the company's industry.
3. Merges and structures the research into one clean record.
4. Runs **two Google Gemini analysis steps in sequence**:
   - **Person + Company Profile.** Personal profile, company profile, interests and unique facts.
   - **Pain Points + Solutions.** A pain point / evidence / solution table and the top 5 highest-ROI automation opportunities.
5. Builds a **styled HTML research report**.
6. **Emails the report through Gmail** so a consultant can read it before the call.

The form describes its own purpose as: *"PREPARING PITCH DECK AND INFORMATION ABOUT THE CLIENT"*.

---

## 2. Objectives

- Remove the manual research a consultant does before a discovery call.
- Collect lead intelligence from several sources (LinkedIn, the company website, the open web) in a single run.
- Turn raw research into structured, readable insights with an LLM.
- Map the lead's likely pain points to the agency's service offering:
  - AI assistants and chatbots
  - RAG systems
  - Workflow automation
  - Decision-making agents
  - SaaS AI integration
  - Internal tools
- Send a consistent, professionally formatted report to the team inbox for every submission.

---

## 3. Technologies, Tools, APIs and Integrations

| Category | Technology | Node(s) | Purpose |
|---|---|---|---|
| Automation platform | **n8n** (cloud) | All | Workflow orchestration and execution |
| Lead intake | **n8n Form Trigger** | `On form submission` | Hosted web form that starts the workflow |
| LinkedIn scraping | **Apify**: actor *LinkedIn Profile Posts Scraper (No Cookies)* (`harvestapi/linkedin-profile-posts`, actor ID `A3cAPGpwBEG8RJwse`) | `Run an Actor and get dataset` | Scrapes recent LinkedIn posts for the profile |
| Web crawling | **Tavily** (Crawl) | `Crawl` | Crawls the company website |
| Web search | **Tavily** (Search) | `Search` | Searches for industry challenges / pain points |
| AI / LLM | **Google Gemini** (model `models/gemini-4-hydrogen`, "Gemini 4 Hydrogen") | `Person + Company Profile`, `Pain Points + Solutions` | Generates the profile and opportunity analysis as HTML |
| Data processing | **JavaScript (n8n Code node)** | `Code in JavaScript`, `Code in JavaScript1`, `Code in JavaScript2`, `Code in JavaScript3` | Normalizes data and builds HTML |
| Data shaping | n8n **Merge**, **Aggregate**, **Edit Fields (Set)** | `Merge`, `Aggregate`, `Edit Fields` | Combines and structures the parallel results |
| Rendering | n8n **HTML** node | `HTML` | Holds the final report HTML |
| Delivery | **Gmail** | `Send a message` | Emails the report |

### Credentials required

| Service | Authentication used |
|---|---|
| Apify | Apify OAuth2 (`apifyOAuth2Api`) |
| Tavily | Tavily API credential |
| Google Gemini | Google Gemini API credential |
| Gmail | Gmail OAuth2 credential |

---

## 4. Planning and Design Approach

The canvas's sticky notes describe a staged pipeline. The workflow is built in these stages:

| Stage | Canvas section | Responsibility |
|---|---|---|
| 1 | **Intake Trigger** | Collect 4 data points and start 3 parallel research branches |
| 2 | **Multi-Source Intelligence Gathering (parallel execution)** | Branch 1: LinkedIn. Branch 2: company website. Branch 3: industry intel |
| 3 | **Data Fusion Engine** | Merge 3 streams, aggregate them into one array, structure clean fields |
| 4 | **Dual AI Analyst System** | Analyst 1: profile builder. Analyst 2: opportunity finder (sequential) |
| 5 | **HTML Report Builder** | Combine lead header, both AI reports and CSS styling into email-ready HTML |
| 6 | **Delivery** | Send the report through Gmail |

Main design decisions:

- **Parallel research.** The three research branches don't depend on each other, so they all start from the trigger at the same time.
- **Normalization before fusion.** Each branch ends in a small Code node that reduces the API response to the fields the next stage needs.
- **Sequential AI analysis.** The second Gemini call gets the first call's profile output as context. This lets the pain-point analysis use what's already known about the person and company.
- **HTML-native AI output.** Both prompts ask Gemini for raw HTML (not wrapped in a code fence), so the output can go straight into the email template.

---

## 5. Architecture

```
┌──────────────────────┐
│  On form submission  │  (Form Trigger: name, email, linkedin_url, company_website)
└──────────┬───────────┘
           │ fan-out (parallel)
   ┌───────┼──────────────────────────┐
   ▼       ▼                          ▼
┌────────────────┐ ┌──────────────┐ ┌──────────────┐
│ Apify: Run     │ │ Tavily:      │ │ Tavily:      │
│ Actor & get    │ │ Crawl        │ │ Search       │
│ dataset        │ │ (website)    │ │ (industry)   │
└───────┬────────┘ └──────┬───────┘ └──────┬───────┘
        ▼                 ▼                ▼
┌────────────────┐ ┌──────────────┐ ┌──────────────┐
│ Code in        │ │ Code in      │ │ Code in      │
│ JavaScript     │ │ JavaScript1  │ │ JavaScript2  │
│ (posts → HTML) │ │ (site text)  │ │ (insights)   │
└───────┬────────┘ └──────┬───────┘ └──────┬───────┘
        │ input 1         │ input 2        │ input 3
        └─────────────────┼────────────────┘
                          ▼
                   ┌─────────────┐
                   │    Merge    │ (3 inputs)
                   └──────┬──────┘
                          ▼
                   ┌─────────────┐
                   │  Aggregate  │ (all item data → data[])
                   └──────┬──────┘
                          ▼
                   ┌─────────────┐
                   │ Edit Fields │ (Linkedin_Post, Company_info, Pain_points)
                   └──────┬──────┘
                          ▼
             ┌──────────────────────────┐
             │ Gemini: Person + Company │
             │ Profile                  │
             └────────────┬─────────────┘
                          ▼
             ┌──────────────────────────┐
             │ Gemini: Pain Points +    │
             │ Solutions                │
             └────────────┬─────────────┘
                          ▼
                ┌───────────────────┐
                │ Code in           │
                │ JavaScript3       │ (full HTML email + subject)
                └─────────┬─────────┘
                          ▼
                    ┌──────────┐
                    │   HTML   │
                    └────┬─────┘
                         ▼
                ┌─────────────────┐
                │ Gmail: Send a   │
                │ message         │
                └─────────────────┘
```

---

## 6. Mermaid Flowchart

```mermaid
flowchart LR
    A["On form submission<br/>(Form Trigger)"] --> B["Run an Actor and get dataset<br/>(Apify LinkedIn Posts)"]
    A --> C["Crawl<br/>(Tavily)"]
    A --> D["Search<br/>(Tavily)"]

    B --> E["Code in JavaScript<br/>Posts to HTML"]
    C --> F["Code in JavaScript1<br/>Website content"]
    D --> G["Code in JavaScript2<br/>Industry insights"]

    E -->|"input 1"| H["Merge<br/>(3 inputs)"]
    F -->|"input 2"| H
    G -->|"input 3"| H

    H --> I["Aggregate<br/>(all item data)"]
    I --> J["Edit Fields<br/>Linkedin_Post / Company_info / Pain_points"]
    J --> K["Person + Company Profile<br/>(Google Gemini)"]
    K --> L["Pain Points + Solutions<br/>(Google Gemini)"]
    L --> M["Code in JavaScript3<br/>Build HTML email"]
    M --> N["HTML"]
    N --> O["Send a message<br/>(Gmail)"]

    classDef trigger fill:#FF8C00,stroke:#CC5500,color:#fff;
    classDef research fill:#FFE0B2,stroke:#FB8C00,color:#000;
    classDef ai fill:#FFB74D,stroke:#E65100,color:#000;
    classDef output fill:#FFCC80,stroke:#EF6C00,color:#000;
    class A trigger;
    class B,C,D,E,F,G research;
    class K,L ai;
    class M,N,O output;
```

---

## 7. Complete Workflow Explanation

### Stage 1: Lead intake
A lead fills in the hosted n8n form **"CONTACT INFO"**. All four fields are required. When the form is submitted, the trigger sends one item to all three research branches at once.

### Stage 2: Parallel intelligence gathering
- **LinkedIn branch.** Apify runs the `harvestapi/linkedin-profile-posts` actor against the submitted LinkedIn URL and returns the dataset of posts. A Code node turns the posts into an HTML block.
- **Company branch.** Tavily crawls the submitted company website. A Code node keeps the first page's raw content, up to 30,000 characters.
- **Industry branch.** Tavily searches for `<domain> industry biggest challenge`, using an advanced answer. A Code node keeps the generated answer as `industryInsights`.

### Stage 3: Data fusion
The **Merge** node (3 inputs) combines the three normalized items. **Aggregate** collects them into one `data` array. **Edit Fields** maps them to three named fields:
- `Linkedin_Post` ← `data[0].htmlContent`
- `Company_info` ← `data[1].companyInfo`
- `Pain_points` ← `data[2].industryInsights`

### Stage 4: Dual AI analysis
1. **Person + Company Profile** (Gemini) gets `Linkedin_Post` and `Company_info`. It returns HTML with four sections: *Person Profile*, *Company Profile*, *Interests* and *Unique Facts*.
2. **Pain Points + Solutions** (Gemini) gets the first model's output plus `Pain_points`. It returns HTML with *Opportunities*, a *Pain Points and Solutions* table (Pain Point / Evidence / Solution) and the *5 highest-ROI opportunities*.

### Stage 5: Report building
**Code in JavaScript3** combines a styled HTML document from:
- a header banner
- a *Lead Information* block (name, email, LinkedIn, company)
- the profile report and the opportunities report
- a footer

It also builds a `subject` string. The **HTML** node passes the generated HTML through.

### Stage 6: Delivery
**Send a message** (Gmail) emails the report HTML to the configured recipient. The subject includes the lead's name and website.

---

## 8. Node-by-Node Functionality

### 1. `On form submission`: Form Trigger (v2.4)
| Setting | Value |
|---|---|
| Form title | `CONTACT INFO` |
| Description | `PREPARING PITCH DECK AND INFORMATION ABOUT THE CLIENT` |
| Fields | `name` (FULL NAME, required), `email` (Email Address, type email, required), `linkedin_url` (LinkedIn Profile URL, required), `company_website` (Company Website, required) |
| Output | `{ name, email, linkedin_url, company_website, ... }` |
| Connects to | `Run an Actor and get dataset`, `Search`, `Crawl` (in parallel) |

### 2. `Run an Actor and get dataset`: Apify (v1)
| Setting | Value |
|---|---|
| Operation | Run actor and get dataset |
| Actor | LinkedIn Profile Posts Scraper (No Cookies), `harvestapi/linkedin-profile-posts` |
| Authentication | Apify OAuth2 |
| Input body | `targetUrls: ["{{ $json.linkedin_url }}"]`, `maxPosts: 30`, `includeQuotePosts: true`, `includeReposts: true`, `scrapeComments: false`, `scrapeReactions: false`, `maxComments: 5`, `maxReactions: 5` |
| Output | One item per scraped post |

### 3. `Code in JavaScript`: LinkedIn formatter
- Reads all items. Takes profile info from the first item (`author.publicIdentifier`).
- Maps up to 30 posts to `{ content, date (publishedAt), url (linkedinUrl) }`.
- Builds an HTML block with a profile header and the post list.
- **Output:** `{ profileId, postsCount, htmlContent }` → Merge **input 1**.

### 4. `Crawl`: Tavily (v1)
| Setting | Value |
|---|---|
| Resource | `crawl` |
| URL | `{{ $json.company_website }}` |
| Options | Defaults |

### 5. `Code in JavaScript1`: Company content extractor
- Reads `results[0].raw_content` and `base_url` from the Tavily response.
- **Output:** `{ companyWebsite, companyInfo (first 30,000 chars), hasCompanyData }` → Merge **input 2**.

### 6. `Search`: Tavily (v1)
| Setting | Value |
|---|---|
| Query | Domain taken from `company_website` (removes `https://`, `http://`, `www.` and any path), followed by ` industry biggest challenge` |
| `include_answer` | `advanced` |
| `search_depth` | `advanced` |
| `max_results` | `1` |

### 7. `Code in JavaScript2`: Industry insights extractor
- **Output:** `{ industryInsights: answer || 'No insights found', hasPainPoints }` → Merge **input 3**.

### 8. `Merge` (v3.2)
- `numberInputs: 3`. Combines the three branch outputs into one stream.

### 9. `Aggregate` (v1)
- Mode: **aggregate all item data**. Produces one item: `{ data: [ linkedinItem, companyItem, industryItem ] }`.

### 10. `Edit Fields`: Set (v3.4)
| Field | Expression |
|---|---|
| `Linkedin_Post` | `{{ $json.data[0].htmlContent }}` |
| `Company_info` | `{{ $json.data[1].companyInfo }}` |
| `Pain_points` | `{{ $json.data[2].industryInsights }}` |

### 11. `Person + Company Profile`: Google Gemini (v1.1)
- **Model:** `models/gemini-4-hydrogen`
- **Role in prompt:** business development team member at an AI automation agency.
- **Inputs:** `{{ $json.Linkedin_Post }}`, `{{ $json.Company_info }}`
- **Output format (HTML):**
  - Person Profile (H2)
  - Company Profile (H2)
  - Interests (H2, bullet list)
  - Unique Facts (H2, bullet list, at least 2)
- **Output field used downstream:** `content.parts[0].text`

### 12. `Pain Points + Solutions`: Google Gemini (v1.1)
- **Model:** `models/gemini-4-hydrogen`
- **Prompt context:** the agency's six service lines and its focus on production-ready automation.
- **Inputs:** `{{ $json.content.parts[0].text }}` (output of node 11) and `{{ $('Edit Fields').item.json.Pain_points }}`
- **Output format (HTML):**
  - Opportunities (H1)
  - Pain Points and Solutions (H2): table with columns *Pain Point / Evidence / Solution*
  - Opportunities (H2): 5 highest-ROI opportunities, best first

### 13. `Code in JavaScript3`: Report builder
- Pulls both Gemini outputs and the form fields (`name`, `email`, `linkedin_url`, `company_website`).
- Builds a full HTML document with embedded CSS:
  - blue header
  - styled tables
  - lead-info panel
  - divider between the two reports
  - footer: *"Report generated by AI Automation Agency Research System"*
- **Output:** `{ leadName, leadEmail, emailHTML, subject }`, where `subject` = `Research Report: <name> - <company>`.

### 14. `HTML` (v1.2)
- HTML template: `{{ $json.emailHTML }}`.

### 15. `Send a message`: Gmail (v2.2)
| Setting | Value |
|---|---|
| To | A fixed recipient address configured in the node |
| Subject | `Report generated for` / `Name : {{ name }}` / `Website : {{ company_website }}` |
| Message | `{{ $('Code in JavaScript3').item.json.emailHTML }}` |

### Sticky notes (documentation only)
The canvas has sticky notes for *Intake Trigger*, *Multi-Source Intelligence Gathering*, *Data Fusion Engine*, *Dual AI Analyst System*, *HTML Report Builder* and *Why This Workflow Wins*, plus a large background frame. They don't affect execution.

---

## 9. Data Flow and Data Contracts

| Step | Produced by | Key fields |
|---|---|---|
| Intake | On form submission | `name`, `email`, `linkedin_url`, `company_website` |
| LinkedIn | Code in JavaScript | `profileId`, `postsCount`, `htmlContent` |
| Company | Code in JavaScript1 | `companyWebsite`, `companyInfo`, `hasCompanyData` |
| Industry | Code in JavaScript2 | `industryInsights`, `hasPainPoints` |
| Fusion | Aggregate | `data[0..2]` |
| Structured research | Edit Fields | `Linkedin_Post`, `Company_info`, `Pain_points` |
| AI profile | Person + Company Profile | `content.parts[0].text` (HTML) |
| AI opportunities | Pain Points + Solutions | `content.parts[0].text` (HTML) |
| Report | Code in JavaScript3 | `leadName`, `leadEmail`, `emailHTML`, `subject` |
| Delivery | Send a message | Email in the recipient's inbox |

---

## 10. Setup and Configuration

### Prerequisites
- An n8n instance (cloud or self-hosted) with these community/partner nodes available:
  - `@apify/n8n-nodes-apify`
  - `@tavily/n8n-nodes-tavily`
- An **Apify** account with access to the `harvestapi/linkedin-profile-posts` actor
- A **Tavily** API key
- A **Google Gemini** API key
- A **Gmail** account for sending

### Steps
1. **Import the workflow** JSON into n8n.
2. **Create the credentials** in n8n:
   - Apify OAuth2 → assign it to `Run an Actor and get dataset`
   - Tavily API → assign it to `Crawl` and `Search`
   - Google Gemini API → assign it to `Person + Company Profile` and `Pain Points + Solutions`
   - Gmail OAuth2 → assign it to `Send a message`
3. **Set the recipient.** In `Send a message`, set **To** to the inbox that should receive the reports.
4. **Check the Gemini model.** Confirm that the selected model (`models/gemini-4-hydrogen`) is available to your Gemini credential. If it isn't, pick another one.
5. **Optional: adjust the scraping limits** in the Apify input body (`maxPosts`, `includeReposts`, etc.).
6. **Optional: customize the prompts** in the two Gemini nodes to match your agency's services.
7. **Save the workflow.**

---

## 11. Execution Instructions

### Test mode
1. Open the workflow and click **Execute workflow**. The form opens using its test URL.
2. Fill in the form with a real LinkedIn profile URL and company website.
3. Watch each node run, then check the email in the configured inbox.

### Production mode
1. **Publish** the workflow.
2. Share the form's **production URL** (`https://<your-instance>/form/<form-path>`) with leads, or embed it in your booking flow.
3. Each submission starts a full research run and sends one email report.

---

## 12. Testing

Suggested checks for this workflow:

| Test | What to check |
|---|---|
| Form validation | Every field is required. The email field accepts only a valid email format. |
| LinkedIn branch | `Code in JavaScript` output has a `postsCount` greater than 0 and a filled-in `htmlContent`. |
| Company branch | `hasCompanyData` is `true` and `companyInfo` contains website text. |
| Industry branch | `hasPainPoints` is `true` and `industryInsights` isn't `No insights found`. |
| Fusion | `Edit Fields` fills in all three fields from the correct `data[]` index. |
| AI output | Both Gemini nodes return HTML with the requested headings and the pain-point table. |
| Report | `emailHTML` renders correctly. Both AI sections and the lead info block are present. |
| Delivery | The email arrives with the expected subject and renders as HTML. |

---

## 13. Outputs

- **Primary output:** an HTML email titled **"AI Automation Consultation - Research Report"**, containing:
  - **Lead Information:** name, email, LinkedIn, company
  - **Person Profile**, **Company Profile**, **Interests** and **Unique Facts**
  - **Opportunities**: a **Pain Points and Solutions** table (Pain Point / Evidence / Solution) and the **5 highest-ROI automation opportunities**
  - Footer: *"This report was automatically generated using n8n + Gemini AI"*
- **Email subject:** `Report generated for Name : <name> Website : <company_website>`
- **Intermediate output** (available in the execution data): `leadName`, `leadEmail`, `emailHTML`, `subject` from `Code in JavaScript3`

---

## 14. Error Handling

What the workflow does today:

- **Fallback values in Code nodes:**
  - Missing post fields default to empty strings.
  - A missing LinkedIn identifier shows as `Unknown`.
  - Missing crawl content gives an empty `companyInfo` with `hasCompanyData: false`.
  - A missing search answer gives `industryInsights: 'No insights found'` with `hasPainPoints: false`.
- **Optional chaining** (`?.`) in the Code nodes stops crashes when the API responses have no `author` or `results` data.
- **Form-level validation.** All four form fields are required.

What it doesn't have (as currently configured):

- No error workflow, error trigger, retry-on-fail or continue-on-fail settings on any node.
- If any research branch fails (for example, an Apify or Tavily error), the run stops and no email is sent.
- The `hasCompanyData` and `hasPainPoints` flags are generated, but no downstream node reads them.

---

## 15. Important Technical Notes

1. **The merge order matters.** `Edit Fields` reads `data[0]`, `data[1]` and `data[2]` by position. That order depends on the Merge inputs: LinkedIn → input 1, Crawl → input 2, Search → input 3. If you rewire the Merge inputs, the field mapping breaks.
2. **Company content limit.** `Code in JavaScript1` keeps up to **30,000** characters, even though its inline comment says "First 3000 chars".
3. **The model differs from the sticky note.** The *Dual AI Analyst System* sticky note mentions *Gemini 2.5 Flash*. Both Gemini nodes are actually set to `models/gemini-4-hydrogen`.
4. **Post count vs. the "Last 30 days" label.** The LinkedIn HTML is headed *"Recent Posts (Last 30 days)"*, but the code limits by count (up to 30 posts), not by date.
5. **LinkedIn link in the report.** `Code in JavaScript3` builds the link as `https://linkedin.com/in/${linkedin_url}`. The form asks for a full profile URL, so the link in the report contains the URL twice.
6. **The HTML node is pass-through.** The Gmail node reads `emailHTML` straight from `Code in JavaScript3`, not from the `HTML` node's output.
7. **Multi-line email subject.** The Gmail subject expression contains line breaks.
8. **The generated `subject` field isn't used.** `Code in JavaScript3` creates a `subject` (`Research Report: ...`), but Gmail uses its own subject expression.
9. **The Search query uses only the domain.** The query reduces the website to its bare domain, and only 1 result is requested. The insight comes mainly from Tavily's advanced `answer`.
10. **Execution order.** The workflow uses execution order `v1`.
11. **Costs.** Each run uses Apify actor credits, Tavily credits (one crawl and one search) and two Gemini calls.

---

## 16. Use Cases

The workflow's sticky note lists these target users:

- **Sales Development Reps:** research before outreach or a discovery call
- **VC Firms and Angel Investors:** background on founders and companies
- **Consulting Agencies:** pre-consultation briefs mapped to their services
- **Business Development Teams:** consistent lead dossiers at scale

Built-in primary use: an **AI automation agency** preparing consultants for free consultation calls with tailored pain points, solutions and ROI opportunities.

---

## 17. Project Summary

The **AI Lead Intelligence System** turns a four-field form submission into a full research briefing:

- It gathers intelligence from **LinkedIn (Apify)**, the **company website (Tavily Crawl)** and the **open web (Tavily Search)** in parallel.
- It combines the results into a structured record.
- It runs **two chained Google Gemini analyses**: profile building, then opportunity finding.
- It sends a **styled HTML report through Gmail**.

The workflow is built from 15 functional n8n nodes, plus sticky notes for documentation. It shows parallel fan-out, data fusion, prompt-driven LLM analysis and automated reporting in a production-style n8n pipeline.

---

## Contact

<div align="center">

<a href="https://www.linkedin.com/in/sandeep601/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-Sandeep%20Kumar-FF6B00?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:sndp5432@gmail.com">
  <img src="https://img.shields.io/badge/Email-sndp5432%40gmail.com-FF6B00?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/Sandeep600-ai" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-Sandeep%20Kumar-FF6B00?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<br/><br/>

**© 2026 Sandeep Kumar. All Rights Reserved.**

</div>