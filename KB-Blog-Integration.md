# KB ↔ Blog Integration

This page summarizes how WABAR ties **AI-generated blog posts** to the [Knowledge Base](Knowledge-Base). Full technical detail lives in [`kb-blog-integration.md`](https://github.com/innosaint-uche/WABAR-docs/blob/main/kb-blog-integration.md).

## Schema

### `blog_posts/{slug}`

| Field | Type | Notes |
| :--- | :--- | :--- |
| `title` | string | |
| `slug` | string | URL slug |
| `body` | string | Markdown |
| `primarySources` | array of refs | Top 3–5 KB resources, surfaced in the reader |
| `secondarySources` | array of refs | Supporting resources |
| `knowledgeBaseResources` | array | Detailed link records (anchor text, position, etc.) |
| `generatedAt` | timestamp | |
| `model` | string | e.g. `gemini-1.5-pro` |

## Cloud Function: `generateBlogWithKB()`

- **Trigger**: `onCall` (admin only — `request.auth.token.admin == true`).
- **Inputs**: `brief`, `category`, optional `tags`.
- **Steps**:
  1. Query `knowledge_base_resources` matching the brief category/tags, ordered by `trustScore`.
  2. Build a system + user prompt that interleaves KB excerpts with the brief.
  3. Call the configured AI provider (Gemini or OpenAI).
  4. Parse the model output for inline citations and reconcile against the KB list.
  5. Persist the blog post with `primarySources` / `secondarySources`.
  6. Increment usage counters on each cited KB resource.

## Frontend Update (`Blog.tsx`)

The blog reader has been updated to render a **Sources Used** card group:

- Renders `primarySources` first, larger.
- Each card shows source title, trust badge (numeric score color-coded), and outbound link.
- Falls back gracefully when sources are missing (legacy posts).

## Operational Notes

- The function is **admin-only** and not exposed to public callers.
- Generated posts default to a draft state and require manual publish.
- Generated text is logged to the audit trail with the model name and prompt hash for repeatability.

See also: [Knowledge Base](Knowledge-Base), [Rowy CMS](Rowy-CMS).
