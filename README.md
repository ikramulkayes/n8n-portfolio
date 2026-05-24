# n8n Automation Portfolio — Md Ikramul Kayes

Production n8n workflows built for real clients across multiple industries. These workflows power AI voice agents, chatbots, lead generation pipelines, CRM integrations, cold outreach systems, and content automation.

**Tech Stack:** n8n, OpenAI, Google Gemini, Azure OpenAI, Retell AI, Groq, Qdrant, Apify, Tavily, Firecrawl, Telegram, GoHighLevel, Google Sheets, Airtable, Gmail, LinkedIn API, Docker

---

## Voice AI & Retell AI Agents

### 1. AI Frontdesk — RAG-Powered Phone Receptionist
![AI Frontdesk](screenshots/Screenshot%202026-05-24%20205229.png)
![AI Frontdesk Detail](screenshots/Screenshot%202026-05-24%20205255.png)

A production AI-powered phone receptionist that handles inbound calls with two core capabilities:
- **Appointment Booking** — schedules appointments directly into Google Calendar
- **RAG-based Information Retrieval** — answers questions about store hours, return policies, and product details using a Qdrant vector database
- 3-step pipeline: Qdrant collection creation → Document embedding → Retell AI deployment

**Tech:** n8n, Retell AI, Qdrant Vector Store, Google Drive, Document Embedding, HTTP APIs

### 2. Retell Voice Agent Creator
![Retell Voice Agent](screenshots/Screenshot%202026-05-24%20205309.png)

Automated pipeline that creates and publishes Retell AI voice agents programmatically:
- Webhook trigger receives configuration
- AI Agent (Google Gemini) generates voice agent parameters
- Creates LLM, Voice Agent, and Knowledge Base via Retell API
- Publishes the agent and responds with deployment details

**Tech:** n8n, Retell AI API, Google Gemini, Webhook, Knowledge Base API

### 3. AI Outbound Calling System
![AI Call](screenshots/Screenshot%202026-05-24%20205144.png)

Automated outbound AI calling system for a client's sales team:
- Reads contact list from Google Sheets
- Initiates calls via Retell AI API
- Monitors call status with polling loop
- Updates CRM (Google Sheets) with call outcomes
- Conditional logic for call completion tracking

**Tech:** n8n, Retell AI, Google Sheets, HTTP Request, Wait/Loop

### 4. GHL + Retell AI Call Integration
![GHL Call](screenshots/Screenshot%202026-05-24%20205211.png)

GoHighLevel CRM integrated with Retell AI for automated calling:
- Retell API for initiating and monitoring calls
- Loop Over Items for batch calling
- Google Sheets for call logging and CRM updates
- Wait loop for call completion polling
- CSV export for reporting

**Tech:** n8n, Retell AI, GoHighLevel, Google Sheets, Loop, Wait

### 5. AI Call System — Photography Business
![AI Call Photography](screenshots/Screenshot%202026-05-24%20205255.png)

Complex AI calling workflow for a photography studio:
- Multi-branch call handling
- Retell AI voice agent integration
- Google Calendar appointment booking
- Lead qualification and routing
- CRM status updates

**Tech:** n8n, Retell AI, Google Calendar, GoHighLevel, Conditional Logic

### 6. Call Monitoring Agent
![3 Days Agent](screenshots/Screenshot%202026-05-24%20205335.png)

Scheduled workflow that monitors ongoing Retell AI phone calls:
- Runs on a cron schedule
- Checks call status via Retell API
- Conditional routing based on "Is the call ongoing?"
- Wait and retry loop for active calls

**Tech:** n8n, Retell AI API, Schedule Trigger, Conditional Logic

---

## AI Chatbots & Agents

### 7. Telegram AI Agent with Voice Transcription
![Lead Agent](screenshots/Screenshot%202026-05-24%20204236.png)

Multi-modal Telegram bot that handles both text and voice messages:
- Telegram Trigger receives messages
- Conditional routing: voice messages vs text
- Voice messages transcribed via OpenAI Whisper
- AI Agent processes with OpenAI Chat Model + Simple Memory
- Integrates with Lead Scraping sub-workflow for CRM enrichment

**Tech:** n8n, Telegram, OpenAI (Whisper + GPT), Simple Memory, Sub-workflow

### 8. Telegram Agent — Full CRM Integration
![Telegram Agent](screenshots/Screenshot%202026-05-24%20204323.png)

Production Telegram chatbot with full CRM and calendar integration:
- Telegram trigger with file handling
- OpenAI transcription for voice messages
- AI Agent with memory for contextual conversations
- Google Calendar integration for appointment booking
- Gmail integration for email notifications

**Tech:** n8n, Telegram, OpenAI, Google Calendar, Gmail, Simple Memory

### 9. Gemini Search — AI Chatbot with Memory
![Gemini Search](screenshots/Screenshot%202026-05-24%20205739.png)

Webhook-triggered AI chatbot using Google Gemini with conversation memory:
- Webhook receives chat messages
- AI Agent with Google Gemini Chat Model
- Redis Chat Memory for persistent conversations
- Auto-fixing Output Parser for reliable structured responses
- Structured Output Parser for consistent JSON formatting

**Tech:** n8n, Google Gemini, Webhook, Redis Chat Memory, Output Parsers

### 10. Multi-Agent Webhook System
![Webhook Gemini](screenshots/Screenshot%202026-05-24%20205725.png)

Complex multi-agent system with webhook interface:
- Dual webhook endpoints for different use cases
- AI Agent with Google Gemini (multiple models)
- Auto-fixing Output Parser chain
- Structured Output Parser for reliable responses
- Firecrawl/Apify integration for data extraction

**Tech:** n8n, Google Gemini, Webhook, Multi-Agent, Output Parsers

### 11. AI Agent with Azure OpenAI
![My Workflow 3](screenshots/Screenshot%202026-05-24%20205628.png)

AI chatbot using Azure OpenAI with sub-workflow capabilities:
- Chat message trigger
- AI Agent with Google Gemini Chat Model
- Auto-fixing Output Parser
- Structured Output Parser
- Multiple Gemini model chain

**Tech:** n8n, Google Gemini, Azure OpenAI, Chat Trigger, Output Parsers

### 12. Outreach Chat Agent with Airtable
![Outreach Step 1](screenshots/Screenshot%202026-05-24%20204444.png)

AI-powered chat agent for outreach automation:
- Receives chat messages
- Groq Chat Model for fast inference
- Window Buffer Memory for conversation context
- Airtable integration for lead record management (search + create)

**Tech:** n8n, Groq, Airtable, Window Buffer Memory, AI Agent

---

## Lead Generation & Web Scraping

### 13. Lead Scraping Pipeline
![Lead Scraping](screenshots/Screenshot%202026-05-24%20204227.png)

Automated lead scraping pipeline using Apify:
- Sub-workflow triggered by parent workflows
- Apify API integration for web data extraction
- Edit Fields for data normalization
- Remove Duplicates for data quality
- Google Sheets for lead storage
- Rate limiting to respect API quotas

**Tech:** n8n, Apify API, Google Sheets, Data Deduplication

### 14. Lead Research — AI-Powered Analysis
![Lead Research](screenshots/Screenshot%202026-05-24%20204248.png)

AI-enhanced lead research with Google Sheets integration:
- Google Sheets input for target companies
- Loop Over Items for batch processing
- Searching Agent for web research
- OpenAI for analysis and summarization
- Auto-fixing Output Parser for reliability

**Tech:** n8n, OpenAI, Google Sheets, Searching Agent, Output Parser

### 15. Lead Researcher V2 — Multi-Agent Research System
![Lead Researcher V2](screenshots/Screenshot%202026-05-24%20204421.png)

Advanced multi-agent lead research workflow:
- Google Sheets input for target companies
- Loop Over Items for batch processing
- Searching Agent + Tool Calling Agent
- Multiple OpenAI models for different tasks
- Client website scraping integration
- Auto-fixing Output Parser for reliability

**Tech:** n8n, OpenAI (multiple models), Google Sheets, Apify, Multi-Agent

### 16. Client Website Scraper — AI Analysis
![Scrap Client Website](screenshots/Screenshot%202026-05-24%20204403.png)

Intelligent website scraping with AI analysis:
- Triggered by parent workflow
- Tavily API for web content extraction
- Conditional logic for content validation
- AI Agent with OpenAI for content analysis and summarization

**Tech:** n8n, Tavily API, OpenAI, Conditional Logic

### 17. Firecrawl Web Extraction
![Firecrawl](screenshots/Screenshot%202026-05-24%20205640.png)

AI-powered web data extraction using Firecrawl:
- Dual webhook endpoints
- AI-powered web data extraction agents
- Scrape URLs and convert to structured markdown
- Respond to Webhook for API integration

**Tech:** n8n, Firecrawl, AI Agent, Webhook, Web Scraping

### 18. Google Review Collector
![Google Review](screenshots/Screenshot%202026-05-24%20204345.png)

Automated Google Maps review collection:
- Sub-workflow triggered by parent
- Google Maps Places API integration
- Get Place ID and Place Info
- Data extraction and formatting

**Tech:** n8n, Google Maps API, HTTP Request

### 19. Apify Business Scraping — Stage 1
![Apify Stage 1](screenshots/Screenshot%202026-05-24%20205703.png)

Web scraping + AI analysis pipeline:
- Execute workflow trigger
- Apify Actor for web data collection
- Wait for scraping completion
- Get dataset items
- AI Agent (Azure OpenAI + Google Gemini) for data analysis
- Structured Output Parser for formatted results

**Tech:** n8n, Apify, Azure OpenAI, Google Gemini, AI Agent

### 20. Apify Business Scraping — Stage 2
![Apify Stage 2](screenshots/Screenshot%202026-05-24%20205653.png)

Follow-up data extraction pipeline:
- Execute workflow trigger
- Apify Actor runner
- Dataset items retrieval
- Data processing and storage

**Tech:** n8n, Apify, Data Processing

---

## Cold Outreach & Email Automation

### 21. Cold Outreach Automation — Full Pipeline
![Cold Outreach](screenshots/Screenshot%202026-05-24%20204503.png)

Enterprise-grade cold outreach system with 7+ color-coded sub-workflows:
- Multi-stage pipeline with organized workflow sections
- Lead research, enrichment, and qualification
- Email personalization with AI
- Campaign tracking and follow-up sequences
- CRM integration for pipeline management

**Tech:** n8n, OpenAI, Gmail, Google Sheets, Multi-stage Pipeline

### 22. AI Email Composer
![Sending Gmail](screenshots/Screenshot%202026-05-24%20204259.png)

AI agent that composes and sends personalized emails:
- Triggered by parent workflow
- AI Agent with OpenAI Chat Model
- Auto-fixing Output Parser for email formatting
- Structured Output Parser for consistent email structure
- Gmail integration for automated sending

**Tech:** n8n, OpenAI, Gmail, Structured Output Parser

### 23. Email Warmup Automation
![Email Warmup](screenshots/Screenshot%202026-05-24%20204518.png)

Email warmup automation for deliverability:
- Scheduled execution with Date & Time node
- Gmail message retrieval and analysis
- Loop Over Items for batch reply processing
- Automated reply generation to build email reputation

**Tech:** n8n, Gmail, Loop, Date & Time, Scheduling

---

## Content & Social Media Automation

### 24. Blog Automation — Gemini
![Blog Automation Gemini](screenshots/Screenshot%202026-05-24%20203506.png)

End-to-end blog content automation using Google Gemini:
- Automated blog content generation from topics
- SEO optimization and keyword integration
- Multi-stage processing with detailed documentation
- WordPress/CMS publishing integration

**Tech:** n8n, Google Gemini, Content Generation, SEO, CMS Integration

### 25. Blog Automation — OpenAI
![Blog Automation OpenAI](screenshots/Screenshot%202026-05-24%20204955.png)

Alternative blog automation pipeline using OpenAI:
- Multi-stage content pipeline
- OpenAI for content generation
- SEO-optimized output formatting
- Publishing automation

**Tech:** n8n, OpenAI, Content Generation, Publishing

### 26. LinkedIn Posts from Blogs
![LinkedIn Posts](screenshots/Screenshot%202026-05-24%20204613.png)

Automated LinkedIn content repurposing from blog posts:
- Blog content extraction
- AI-powered LinkedIn post generation
- Engagement optimization
- Automated posting with media

**Tech:** n8n, AI Agent, LinkedIn API, Content Repurposing

### 27. Social Media Posts Generator
![Social Media Generator](screenshots/Screenshot%202026-05-24%20205021.png)

Multi-platform social media content generation:
- Complex workflow with multiple content streams
- Platform-specific formatting (LinkedIn, Twitter, Facebook)
- Image and media handling
- Scheduling and posting automation

**Tech:** n8n, OpenAI, Multiple Social Platforms, Media Processing

### 28. Multi-Platform Social Media Poster
![Post To Social Media](screenshots/Screenshot%202026-05-24%20205047.png)

Parallel posting to multiple social platforms:
- Platform-specific content adaptation
- Image/video handling per platform
- Post scheduling and tracking
- Multi-channel distribution

**Tech:** n8n, LinkedIn, Twitter/X, Facebook, Media APIs

### 29. LinkedIn Content Publisher
![Post to LinkedIn](screenshots/Screenshot%202026-05-24%20205113.png)

Focused LinkedIn content automation:
- Content generation with AI
- LinkedIn API integration
- Media attachment handling
- Engagement tracking

**Tech:** n8n, LinkedIn API, AI Content Generation

---

## CRM & Calendar Integration

### 30. Calendar AI Assistant
![Calendar Update](screenshots/Screenshot%202026-05-24%20204312.png)

AI-powered calendar event management:
- Google Calendar event monitoring
- AI Agent for intelligent event processing
- OpenAI for understanding event context
- Automated updates and notifications
- Google Sheets for logging

**Tech:** n8n, Google Calendar, OpenAI, AI Agent, Google Sheets

### 31. Telegram CRM with Image OCR & QR Scanning
![Telegram CRM OCR](screenshots/Screenshot%202026-05-24%20205556.png)

Enterprise Telegram bot with OCR and QR code scanning:
- Telegram trigger for message/image handling
- OCR processing for business card scanning
- QR code recognition and data extraction
- GoHighLevel CRM integration for contact creation
- Multi-branch workflow for different input types

**Tech:** n8n, Telegram, OCR, QR Processing, GoHighLevel CRM

### 32. Telegram + Google Sheet CRM
![Telegram GSheet CRM](screenshots/Screenshot%202026-05-24%20205522.png)

Full Telegram-based CRM system with Google Sheets backend:
- Complex multi-node Telegram bot
- Google Sheets as CRM database
- Contact management and tracking
- Automated responses and routing

**Tech:** n8n, Telegram, Google Sheets, CRM Automation

### 33. GHL Contact Seeder
![GHL Contacts](screenshots/Screenshot%202026-05-24%20205800.png)

CRM data seeding and migration tool:
- Manual trigger for batch processing
- Contact data preparation (15 sample contacts)
- GoHighLevel Create/Update Contact API
- Import summary and verification

**Tech:** n8n, GoHighLevel API, Data Migration

### 34. MVP Email Automation
![MVP Email](screenshots/Screenshot%202026-05-24%20205820.png)

Production email automation for MVP product:
- Active workflow (running in production)
- Email sending and tracking
- CRM integration

**Tech:** n8n, Gmail, Google Sheets

### 35. YT to LinkedIn Automation
![YT LinkedIn](screenshots/Screenshot%202026-05-24%20205830.png)

YouTube content repurposed to LinkedIn posts:
- Conditional logic for content filtering
- Code node for data transformation
- Google Sheets for tracking
- LinkedIn posting with media

**Tech:** n8n, LinkedIn API, Google Sheets, YouTube

### 36. YT to Blog & Newsletter
![YT Blog Newsletter](screenshots/Screenshot%202026-05-24%20205421.png)

YouTube video to blog post and newsletter conversion:
- Video content extraction
- AI-powered blog writing
- Newsletter formatting
- Publishing automation

**Tech:** n8n, AI Content Generation, Newsletter, Blog Publishing

### 37. Free Trial Email System
![Free Trial](screenshots/Screenshot%202026-05-24%20205458.png)

Automated free trial email onboarding:
- Trigger-based email sequences
- User onboarding flow
- Trial tracking and conversion

**Tech:** n8n, Gmail, Email Automation

---

## Summary

| Category | Count | Key Technologies |
|---|---|---|
| Voice AI & Retell AI | 6 | Retell AI, GoHighLevel, Google Calendar |
| AI Chatbots & Agents | 6 | OpenAI, Gemini, Azure OpenAI, Groq, Telegram |
| Lead Gen & Scraping | 8 | Apify, Tavily, Firecrawl, Google Maps API |
| Cold Outreach & Email | 3 | Gmail, AI Email Composition, Email Warmup |
| Content & Social Media | 6 | LinkedIn, Twitter, Blog CMS, YouTube |
| CRM & Calendar | 8 | GoHighLevel, Telegram, Google Sheets, OCR |
| **Total** | **37** | |

---

## About Me

**Md Ikramul Kayes** — AI Agent & RAG Developer

- Currently AI Engineer at a Canadian AI startup
- 2.5+ years building production AI systems for international clients
- NLP researcher with paper under review at ACL Rolling Review
- Expertise: n8n, Retell AI, RAG, LangChain, OpenAI, FastAPI, Docker

**Contact:** ikramul.kayes@gmail.com | [LinkedIn](https://linkedin.com/in/md-ikramul-kayes-753674214) | [GitHub](https://github.com/ikramulkayes)
