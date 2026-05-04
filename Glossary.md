# Glossary

Domain terminology used across WABAR documentation.

| Term | Definition |
| :--- | :--- |
| **WABA** | WhatsApp Business Account — the Meta entity that owns phone numbers and templates for a business. |
| **WABAR** | Radoss-hosted partner platform that manages many WABAs on behalf of tenants. |
| **BSP** | Business Solution Provider — a Meta-recognized partner that resells WABA access. |
| **Tenant** | A single Organization in WABAR; owns one or more WABA references. |
| **Tenant Policy** | Per-org governance config — rate limits, allowed template categories, broadcast permissions, billing stage. |
| **Default Tenant Policy** | The conservative policy created at onboarding time. |
| **Embedded Signup** | Meta's official OAuth-style flow that connects a business's WABA assets to a partner platform without sharing passwords. |
| **OBA** | Official Business Account — the "green tick" verified status with Meta. |
| **24-hour Window** | The customer-service session window where free-form replies are allowed at session pricing. |
| **Template** | A pre-approved Meta message format (utility, marketing, authentication). |
| **Template Category** | The Meta category assigned to a template; gates pricing and required opt-in. |
| **Broadcast** | A bulk template send to many recipients; gated by `allow_broadcast` and rate limits. |
| **Interactive Message** | Button or list message format; max 3 quick-reply buttons. |
| **Opt-In** | Recorded user consent to receive outbound WhatsApp messages from a tenant. |
| **Opt-In Registry** | The Firestore collection storing opt-in records. |
| **Hard Violation** | A rate-limit breach that triggers an automatic tenant pause. |
| **Soft Violation** | A rate-limit warning that surfaces to ops without auto-pausing. |
| **Graduation** | Process of increasing a tenant's messaging volume tier per Meta's scaling rules. |
| **Bridge** | Middleware between Botpress and Firebase Functions, authenticated by `BRIDGE_SECRET`. |
| **Botpress** | The self-hosted v12 conversational engine WABAR uses for bot logic. |
| **Rad-BOT** | Internal AI agent persona used for automated replies. |
| **Rowy** | Low-code admin UI mapped onto Firestore; used to manage KB and policy data. |
| **Knowledge Base (KB)** | RAG corpus of authoritative resources used to ground AI-generated content. |
| **KB Resource** | A single document in `knowledge_base_resources`. |
| **Trust Score** | 0–100 reliability rating for a KB resource; 100 = Meta/regulator official. |
| **Primary Source** | A top-N KB resource cited by an AI-generated blog post. |
| **Secondary Source** | A supporting KB resource cited by an AI-generated blog post. |
| **Active Journey** | Conversational state tracked for a specific user in Botpress. |
| **Shared Node** | A WABA managed across multiple integration platforms. |
| **Authority Protocol** | Proprietary verification workflow used to drive Meta OBA. |
| **Token Maintenance** | Scheduled job that decrypts, validates, and refreshes long-lived access tokens. |
| **Bridge Secret** | Shared secret authenticating Botpress → Cloud Functions calls (`BRIDGE_SECRET`). |
| **App Secret** | Meta App secret used to validate webhook signatures (`WHATSAPP_APP_SECRET`). |
| **Verify Token** | The token Meta echoes back during webhook verification (`WHATSAPP_VERIFY_TOKEN`). |
