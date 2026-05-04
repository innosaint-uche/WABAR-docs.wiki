# Knowledge Base

WABAR's **Knowledge Base (KB)** is a curated, RAG-ready Firestore corpus used to ground AI-generated content (most importantly, blog posts) with verifiable, high-trust sources. It is documented across [`KB-INDEX.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/KB-INDEX.md), [`ai-knowledge-base.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/ai-knowledge-base.md), and [`kb-blog-integration.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/kb-blog-integration.md).

## Goal

> Generate informative, citeable content using only authoritative sources, and surface those sources to readers.

## Core Collection

`knowledge_base_resources/{resourceId}` — each document is one authoritative source, with metadata:

- `title`
- Source (URL, file, or inline text)
- Category (e.g. `meta-policy`, `compliance`, `industry-news`)
- `trustScore` (0–100; see below)
- Counters (e.g. how many blog posts cite it)

## Trust Score

| Score | Source class |
| :--- | :--- |
| **100** | Meta official, NITDA official, WhatsApp official |
| **95** | Government agencies, regulatory bodies |
| **70** | News articles, industry publications |
| **40** | Community blogs, opinion pieces |

The AI prefers higher-score sources first.

## How AI Uses It

1. Take a blog brief / topic from the admin.
2. Query the KB for relevant resources by category + tags.
3. Call OpenAI / Vertex AI (Gemini) with a prompt that includes the top KB documents as context.
4. AI generates a **1500+ word** article with inline citations.
5. Persist:
   - The blog post in `blog_posts/{slug}` with `primarySources` and `secondarySources` arrays.
   - Updated counters on each KB resource.

## Pre-Configured Anchor Resources

The system seeds 5 baseline anchor resources covering Meta's WhatsApp Business API documentation, the Business Messaging Policy, and similar foundational docs. New resources are added via the [Rowy CMS](Rowy-CMS).

## Helper Functions

The implementation repo ships a `functions/knowledge-base-helpers.js` module with seven exports for KB management — seeding, ranking, citation extraction, etc. The public docs only describe the contract.

## Citation in the Reader

The blog reader UI surfaces a **Sources Used** section listing the primary KB resources for the article, with their trust score and link. See [KB ↔ Blog Integration](KB-Blog-Integration).
