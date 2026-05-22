# AIDock — Project Workflow Document

---

## 1. Project Goal and Overview

### What is AIDock?
AIDock is a centralized AI tool discovery and learning platform that helps users find the right AI tools and learn how to use them — all in one place.

### Problem
- The AI tools landscape is exploding. New tools launch daily, but there is no single structured place to browse, compare, or learn them.
- Adding a new tool to any directory requires hours of manual research.
- Students — especially in regional communities — have no guided, language-accessible way to learn AI tools.

### Solution
AIDock provides three core solutions in one platform:

| Problem | Solution |
|---|---|
| Too many scattered AI tools | Structured, searchable AI tool directory |
| Manual effort to list tools | AI auto-fills all listing details from a single tool name |
| No guided learning for students | Curated video tutorials in Tamil & English |

---

## 2. Target Users

| User | Benefit |
|---|---|
| **Students** | Discover AI tools for education; learn via Tamil/English tutorials |
| **Professionals** | Find the right tool to boost productivity and career growth |
| **Developers / Creators** | Explore specialized tools by category (coding, design, video, image) |
| **Tool Owners / Startups** | List their AI product and reach a targeted, relevant audience |

---

## 3. Menu Purpose

| Menu | Purpose |
|---|---|
| **Home** | Welcome dashboard with featured tools and platform overview |
| **Explore Tools** | Browse and discover all AI tools in the directory |
| **Add Tools** | Submit a new AI tool — manually or using AI auto-fill |
| **My Tools** | Manage tools submitted by the logged-in user |
| **AI Learn** | Watch curated video tutorials on AI tools in Tamil and English |

---

## 4. Technology Stack

### Frontend
- **Framework:** React 18 (SPA — Single Page Application)
- **Language:** HTML5, CSS3, JavaScript (JSX)
- **Layout:** CSS Grid, Flexbox
- **Hosting:** Vercel / Netlify (static deployment)

### Backend
- **Framework:** Node.js with Express.js
- **Language:** JavaScript / TypeScript
- **API Style:** REST API
- **Hosting:** AWS EC2 / Railway

### Database
- **Primary DB:** PostgreSQL — stores all tool listings (structured relational data)
- **Cache Layer:** Redis — caches frequent search queries and AI responses for speed
- **Search Index:** Elasticsearch — powers fast full-text tool search with ranking

### AI Models & APIs
- **LLM:** Claude API (Anthropic) or GPT-4 (OpenAI) — for tool data extraction and content generation
- **Web Search API:** Serper API / Tavily API — fetches live web results when user searches a tool name
- **Embedding Model:** text-embedding-3 (OpenAI) — converts tool descriptions into vectors for semantic search

### Authentication
- **Auth:** JWT (JSON Web Tokens) + bcrypt for password hashing

---

## 5. Core Backend Workflows

### 5.1 AI Tool Collection — How a Tool Gets into the System

When a user submits a tool using the **"Search with AI"** feature:

```
User enters Tool Name
        │
        ▼
Frontend → POST /api/tools/ai-search { toolName, websiteUrl }
        │
        ▼
Backend: Web Search API (Serper/Tavily)
  → Query: "toolName official site features pricing"
  → Returns: top 5 web page results + snippets
        │
        ▼
Backend: LLM (Claude / GPT-4)
  → Prompt: "Extract structured tool info from these search results"
  → Input: raw web content
  → Output: structured JSON
     {
       name, tagline, description,
       category, pricing, features[],
       pros[], cons[], integrations[],
       useCases[], websiteUrl
     }
        │
        ▼
Backend validates + sanitizes the JSON
        │
        ▼
User reviews and edits the pre-filled form
        │
        ▼
User submits → Tool saved to PostgreSQL (tools table)
        │
        ▼
Tool is indexed in Elasticsearch for search
```

---

### 5.2 Search Engine — How Tool Search Works

When a user types in the Explore Tools search bar:

```
User types: "image generation tool"
        │
        ▼
Frontend → GET /api/tools/search?q=image+generation
        │
        ▼
Backend: Elasticsearch query
  ├── Full-text match on: name, description, features, tags
  ├── Filter by: category, pricing, rating
  └── Score & rank by: relevance score + popularity weight
        │
        ▼
Backend returns: ranked list of matching tools
        │
        ▼
Frontend renders tool cards in the Explore page
```

**Ranking Factors:**
1. Keyword match score (Elasticsearch BM25)
2. Tool popularity (view count, submission count)
3. Completeness of listing (more fields = higher rank)

---

### 5.3 "Search with AI" — Backend Flow in Detail

This is the core AI feature of AIDock. Full technical flow:

```
┌─────────────────────────────────────────────────────────────┐
│                     BROWSER (React SPA)                      │
│  User types "Midjourney" → clicks "Generate with AI"        │
└───────────────────────┬─────────────────────────────────────┘
                        │ POST /api/tools/ai-search
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                    BACKEND (Node.js)                         │
│                                                             │
│  Step 1: Check Redis cache                                  │
│          └── If cached → return instantly (skip Steps 2–4) │
│                                                             │
│  Step 2: Call Web Search API (Serper)                       │
│          Query: "{toolName} features pricing use cases"     │
│          Returns: top 5 URLs + page snippets                │
│                                                             │
│  Step 3: Scrape top pages (optional, for richer data)       │
│          └── Extract main content from HTML                 │
│                                                             │
│  Step 4: Call LLM API (Claude / GPT-4)                     │
│          System Prompt:                                     │
│            "You are a data extractor. Given web content,   │
│             return a JSON object with: name, tagline,       │
│             description, category, pricing, features,       │
│             pros, cons, integrations, useCases, url"        │
│          Input: web content from Step 2–3                   │
│          Output: validated structured JSON                  │
│                                                             │
│  Step 5: Store response in Redis (TTL: 24 hours)           │
│                                                             │
│  Step 6: Return JSON to frontend                            │
└───────────────────────┬─────────────────────────────────────┘
                        │ JSON response
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                     BROWSER (React SPA)                      │
│  Form auto-populated with AI data                           │
│  User reviews → edits if needed → submits                  │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Solution Architecture

Full system interaction map:

```
┌──────────────────────────────────────────────────────────────┐
│                        USER BROWSER                          │
│                  React SPA (home.html)                       │
│         Home · Explore · Add Tools · AI Learn                │
└────────────────────────┬─────────────────────────────────────┘
                         │ HTTPS REST API calls
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                   BACKEND — Node.js / Express                │
│                                                              │
│  ┌────────────┐  ┌─────────────┐  ┌──────────────────────┐  │
│  │  Auth API  │  │  Tools API  │  │   AI Search API      │  │
│  │  /auth/*   │  │  /tools/*   │  │   /tools/ai-search   │  │
│  └────────────┘  └──────┬──────┘  └──────────┬───────────┘  │
│                         │                     │              │
└─────────────────────────┼─────────────────────┼─────────────┘
                          │                     │
          ┌───────────────┘                     │
          │                           ┌─────────┴──────────────┐
          ▼                           │   EXTERNAL AI SERVICES  │
┌──────────────────────┐              │                        │
│   PostgreSQL (DB)    │              │  ┌──────────────────┐  │
│  · users table       │              │  │ Web Search API   │  │
│  · tools table       │◄────────────►│  │ (Serper/Tavily)  │  │
│  · categories table  │              │  └──────────────────┘  │
│  · reviews table     │              │                        │
└──────────────────────┘              │  ┌──────────────────┐  │
                                      │  │ LLM API          │  │
┌──────────────────────┐              │  │ (Claude / GPT-4) │  │
│   Redis (Cache)      │◄────────────►│  └──────────────────┘  │
│  · Search results    │              │                        │
│  · AI responses      │              │  ┌──────────────────┐  │
│  · Session tokens    │              │  │ Embedding Model  │  │
└──────────────────────┘              │  │ (for semantic    │  │
                                      │  │  search)         │  │
┌──────────────────────┐              │  └──────────────────┘  │
│  Elasticsearch       │              └────────────────────────┘
│  · Full-text search  │
│  · Tool ranking      │
│  · Filter + facets   │
└──────────────────────┘
```

### Data Flow Summary

```
User Action → React Frontend
           → REST API (Node.js Backend)
           → [Cache Check] Redis
           → [Data Store] PostgreSQL
           → [Search] Elasticsearch
           → [AI Processing] Web Search API + LLM API
           → Response back to Frontend
           → UI renders result
```

---

## 7. Final Overview

AIDock is not just a tool directory — it is an intelligent ecosystem built to close the gap between the rapid growth of AI technology and the people who need it most.

Today, thousands of AI tools exist across dozens of categories, yet most users — especially students and early-career professionals — struggle to find the right tool, understand what it does, and learn how to use it effectively. AIDock solves all three challenges in a single, cohesive platform.

The platform's AI-powered listing engine eliminates the manual effort of submitting tool data by letting a language model do the research automatically — reducing hours of work to under a minute. The structured tool directory gives users a reliable, searchable, and consistently formatted source of truth for the AI tools landscape. And the AI Learn hub brings learning directly to the user in their own language, making Tamil-language AI education available for the first time in a structured, curated format.

From a technical standpoint, AIDock is designed for scale and speed. Redis caching ensures AI responses are not repeated unnecessarily. Elasticsearch powers fast, ranked search across thousands of tools. PostgreSQL maintains clean, relational data integrity. And the LLM layer abstracts the complexity of web research into a seamless one-click experience for the end user.

The vision for AIDock is simple: **anyone, anywhere, regardless of background or language, should be able to discover the right AI tool and start learning it today.** This platform is the infrastructure that makes that possible.

---

*AIDock — AI Competition Submission*
