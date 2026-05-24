# n8n Automation Portfolio — Md Ikramul Kayes

Production n8n workflows I've built for real clients and products. These workflows power AI voice agents, chatbots, lead generation pipelines, CRM integrations, and business automation systems.

**Tech Stack:** n8n, OpenAI, Google Gemini, Retell AI, LangChain, Qdrant, Apify, Telegram, WhatsApp, GoHighLevel, Google Sheets, Airtable, Gmail, Docker

---

## Voice AI & Retell AI Agents

### 1. AI Frontdesk — RAG-Powered Phone Receptionist
![AI Frontdesk](screenshots/Screenshot%202026-05-24%20205229.png)

A production AI-powered phone receptionist that handles inbound calls with two core capabilities:
- **Appointment Booking** — schedules appointments directly into Google Calendar
- **RAG-based Information Retrieval** — answers questions about store hours, return policies, and product details using a Qdrant vector database

**Tech:** n8n, Retell AI, Qdrant Vector Store, Google Drive, Document Embedding, HTTP APIs

### 2. Retell Voice Agent Creator
![Retell Voice Agent](screenshots/Screenshot%202026-05-24%20205309.png)

Automated pipeline that creates and publishes Retell AI voice agents programmatically:
- Webhook trigger receives configuration
- AI Agent (Google Gemini) generates voice agent parameters
- Creates LLM, Voice Agent, and Knowledge Base via Retell API
- Publishes the agent and responds with deployment details

**Tech:** n8n, Retell AI API, Google Gemini, Webhook, Knowledge Base API

### 3. PCL AI Call — Outbound Calling System
![PCL AI Call](screenshots/Screenshot%202026-05-24%20205144.png)

Automated outbound AI calling system for an apparel business:
- Reads contact list from Google Sheets
- Initiates calls via Retell AI API
- Monitors call status with polling loop
- Updates CRM (Google Sheets) with call outcomes
- Conditional logic for call completion tracking

**Tech:** n8n, Retell AI, Google Sheets, HTTP Request, Wait/Loop

### 4. 3 Days Agent — Call Monitoring Automation
![3 Days Agent](screenshots/Screenshot%202026-05-24%20205335.png)

Scheduled workflow that monitors ongoing Retell AI phone calls:
- Runs on a schedule (cron)
- Checks call status via Retell API
- Conditional routing based on "Is the call ongoing?"
- Wait and retry loop for active calls

**Tech:** n8n, Retell AI API, Schedule Trigger, Conditional Logic

---

## AI Chatbots & Agents

### 5. Telegram AI Agent with Voice Transcription
![Lead Agent](screenshots/Screenshot%202026-05-24%20204236.png)

Multi-modal Telegram bot that handles both text and voice messages:
- Telegram Trigger receives messages
- Conditional routing: voice vs text
- Voice messages transcribed via OpenAI Whisper
- AI Agent processes with OpenAI Chat Model + Simple Memory
- Integrates with Lead Scraping sub-workflow for CRM enrichment

**Tech:** n8n, Telegram, OpenAI (Whisper + GPT), Simple Memory, Sub-workflow

### 6. Telegram Agent — Full CRM Integration
![Telegram Agent](screenshots/Screenshot%202026-05-24%20204323.png)

Production Telegram chatbot with full CRM and calendar integration:
- Telegram trigger with file handling
- OpenAI transcription for voice messages
- AI Agent with memory for contextual conversations
- Google Calendar integration for appointment booking
- Gmail integration for email notifications
- Data enrichment and lead tracking

**Tech:** n8n, Telegram, OpenAI, Google Calendar, Gmail, Simple Memory

### 7. Gemini Search — AI Chatbot with Memory
![Gemini Search](screenshots/Screenshot%202026-05-24%20205421.png)

Webhook-triggered AI chatbot using Google Gemini with conversation memory:
- Webhook receives chat messages
- AI Agent with Google Gemini Chat Model
- Redis Chat Memory for persistent conversations
- Auto-fixing Output Parser for reliable structured responses
- Structured Output Parser for consistent JSON formatting

**Tech:** n8n, Google Gemini, Webhook, Chat Memory, Output Parsers

### 8. Outreach Automation Step 1 — AI Chat Agent with Airtable
![Outreach Step 1](screenshots/Screenshot%202026-05-24%20204444.png)

AI-powered chat agent for outreach automation:
- Receives chat messages
- Groq Chat Model for fast inference
- Window Buffer Memory for conversation context
- Airtable integration for lead record management (search + create)

**Tech:** n8n, Groq, Airtable, Window Buffer Memory, AI Agent

---

## Lead Generation & Web Scraping

### 9. Lead Scraping Pipeline
![Lead Scraping](screenshots/Screenshot%202026-05-24%20204227.png)

Automated lead scraping pipeline using Apify:
- Sub-workflow triggered by parent workflows
- Apify API integration for web data extraction
- Edit Fields for data normalization
- Remove Duplicates for data quality
- Google Sheets for lead storage
- Rate limiting to respect API quotas

**Tech:** n8n, Apify API, Google Sheets, Data Deduplication

### 10. Lead Researcher V2 — Multi-Agent Research System
![Lead Researcher V2](screenshots/Screenshot%202026-05-24%20204421.png)

Advanced multi-agent lead research workflow:
- Google Sheets input for target companies
- Loop Over Items for batch processing
- Searching Agent for web research
- Tool Calling Agent for deeper analysis
- Multiple OpenAI models for different tasks
- Auto-fixing Output Parser for reliability
- Scrape Client Website sub-workflow integration

**Tech:** n8n, OpenAI (multiple models), Google Sheets, Apify, Multi-Agent

### 11. Scrap Client Website — AI-Powered Web Analysis
![Scrap Client Website](screenshots/Screenshot%202026-05-24%20204403.png)

Intelligent website scraping with AI analysis:
- Triggered by parent workflow
- Tavily API for web content extraction
- Conditional logic for content validation
- AI Agent with OpenAI for content analysis and summarization

**Tech:** n8n, Tavily API, OpenAI, Conditional Logic

### 12. Google Review for the Client
![Google Review](screenshots/Screenshot%202026-05-24%20204345.png)

Automated Google Maps review collection:
- Sub-workflow triggered by parent
- Google Maps Places API integration
- Get Place ID and Place Info
- Data extraction and formatting

**Tech:** n8n, Google Maps API, HTTP Request

---

## Cold Outreach & Email Automation

### 13. Cold Outreach Automation Step 2 — Full Pipeline
![Cold Outreach](screenshots/Screenshot%202026-05-24%20204503.png)

Enterprise-grade cold outreach automation with 7+ sub-workflows:
- Multi-stage pipeline with color-coded workflow sections
- Lead research, enrichment, and qualification
- Email personalization with AI
- Campaign tracking and follow-up sequences
- CRM integration for pipeline management

**Tech:** n8n, OpenAI, Gmail, Google Sheets, Multi-stage Pipeline

### 14. Sending Gmail Mail — AI-Powered Email Composition
![Sending Gmail](screenshots/Screenshot%202026-05-24%20204259.png)

AI agent that composes and sends personalized emails:
- Triggered by parent workflow
- AI Agent with OpenAI Chat Model
- Auto-fixing Output Parser for email formatting
- Structured Output Parser for consistent email structure
- Gmail integration for automated sending

**Tech:** n8n, OpenAI, Gmail, Structured Output Parser

### 15. Email Warmup — Automated Email Reputation Building
![Email Warmup](screenshots/Screenshot%202026-05-24%20204518.png)

Email warmup automation for deliverability:
- Scheduled execution
- Gmail message retrieval and analysis
- Loop Over Items for batch reply processing
- Automated reply generation to warm up email reputation

**Tech:** n8n, Gmail, Loop, Date & Time, Scheduling

---

## Content & Social Media Automation

### 16. Blog Automation Gemini — Full Content Pipeline
![Blog Automation](screenshots/Screenshot%202026-05-24%20203506.png)

End-to-end blog content automation using Google Gemini:
- Automated blog content generation from topics
- SEO optimization and keyword integration
- Image generation and formatting
- WordPress/CMS publishing integration
- Multiple processing stages with documentation

**Tech:** n8n, Google Gemini, Content Generation, SEO, CMS Integration

### 17. Blog Automation OpenAI
![Blog Automation OpenAI](screenshots/Screenshot%202026-05-24%20204955.png)

Alternative blog automation pipeline using OpenAI:
- Similar multi-stage content pipeline
- OpenAI for content generation
- SEO-optimized output formatting
- Publishing automation

**Tech:** n8n, OpenAI, Content Generation, Publishing

### 18. LinkedIn Posts from Blogs
![LinkedIn Posts](screenshots/Screenshot%202026-05-24%20204613.png)

Automated LinkedIn content repurposing from blog posts:
- Blog content extraction
- AI-powered LinkedIn post generation
- Engagement optimization
- Automated posting with media

**Tech:** n8n, AI Agent, LinkedIn API, Content Repurposing

### 19. Social Media Posts Generator
![Social Media Generator](screenshots/Screenshot%202026-05-24%20205021.png)

Multi-platform social media content generation:
- Complex workflow with multiple content streams
- Platform-specific formatting (LinkedIn, Twitter, Facebook)
- Image and media handling
- Scheduling and posting automation

**Tech:** n8n, OpenAI, Multiple Social Platforms, Media Processing

### 20. Post To Various Social Media
![Post To Social Media](screenshots/Screenshot%202026-05-24%20205047.png)

Multi-platform social media posting automation:
- Parallel posting to multiple platforms
- Platform-specific content adaptation
- Image/video handling per platform
- Post scheduling and tracking

**Tech:** n8n, LinkedIn, Twitter/X, Facebook, Media APIs

### 21. Post It to LinkedIn (Social Media Generation)
![Post to LinkedIn](screenshots/Screenshot%202026-05-24%20205113.png)

Focused LinkedIn content automation:
- Content generation with AI
- LinkedIn API integration
- Media attachment handling
- Engagement tracking

**Tech:** n8n, LinkedIn API, AI Content Generation

---

## CRM & Calendar Integration

### 22. Update Event from Calendar — AI Calendar Assistant
![Calendar Update](screenshots/Screenshot%202026-05-24%20204312.png)

AI-powered calendar management:
- Google Calendar event monitoring
- AI Agent for intelligent event processing
- OpenAI for understanding event context
- Automated updates and notifications
- Google Sheets for logging

**Tech:** n8n, Google Calendar, OpenAI, AI Agent, Google Sheets

### 23. Telegram HighLevel CRM with Image OCR & QR
![Telegram CRM OCR](screenshots/Screenshot%202026-05-24%20205556.png)

Enterprise Telegram bot with OCR and QR code scanning:
- Telegram trigger for message/image handling
- OCR processing for business card scanning
- QR code recognition and data extraction
- GoHighLevel CRM integration for contact creation
- Multi-branch workflow for different input types

**Tech:** n8n, Telegram, OCR, QR Processing, GoHighLevel CRM

### 24. Metaora — GHL Contacts Seeder
![GHL Contacts](screenshots/Screenshot%202026-05-24%20205458.png)

CRM data seeding and migration:
- Manual trigger for batch processing
- Contact data preparation (15 sample contacts)
- GoHighLevel Create/Update Contact API
- Import summary and verification
- Bulk contact creation/update

**Tech:** n8n, GoHighLevel API, Data Migration

---

## About Me

**Md Ikramul Kayes** — AI Agent & RAG Developer

- Currently AI Engineer at AI Buddy Catalyst Labs (Canada)
- 2.5+ years building production AI systems
- Published NLP researcher (ACL Rolling Review)
- Expertise: n8n, Retell AI, RAG, LangChain, OpenAI, FastAPI, Docker

**Contact:** ikramul.kayes@gmail.com | [LinkedIn](https://linkedin.com/in/md-ikramul-kayes-753674214) | [GitHub](https://github.com/ikramulkayes)
