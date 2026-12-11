# Social Content Repurposer

## What this template does

This workflow turns one long-form piece into scheduled multi-platform posts:

1. Receives a blog post, video script, or transcript through a webhook.
2. Splits the content into sentences and computes the wait until the requested publish time.
3. Rewrites it into two shapes: an X thread (up to five posts) and one LinkedIn post.
4. Waits until the scheduled time, publishes the first X post, replies with the remaining thread pieces, then publishes the LinkedIn post.

It uses a Webhook trigger, so it runs on any n8n instance that can receive webhooks (n8n Cloud, or self-hosted with a reachable URL).

## How to use

1. Import this workflow into n8n (workflow JSON: `n8n-workflow.json` in this repository).
2. Set up the credentials:
   - **X (OAuth2)**: an app at developer.x.com with Read and Write permission; enter the Consumer Key/Secret and Access Token/Secret in n8n's X OAuth2 credential (used by the native X node for the first post).
   - **X Bearer Token** (Header Auth): the Bearer Token from the same app's Keys and Tokens page; used by the HTTP nodes that post the thread replies.
   - **LinkedIn Bearer Token** (Header Auth): a LinkedIn access token from your app in the LinkedIn developer portal.
3. Post content to the workflow's webhook URL with a body containing the long-form text and the desired publish time; the wait node then releases the posts at that time.
4. Activate the workflow. Thread length (default up to five posts) and the LinkedIn post shape are editable in the Code nodes.

## Notes

- The webhook must be reachable by the caller; use your n8n Cloud or tunnel URL.
- Platform APIs rate-limit: keep the thread under the platform's per-hour limits, and note that X and LinkedIn both review API access tiers for new developer apps.

## Provenance

See `PROVENANCE.md` in this directory (exported from n8n 1.x, validated via GitHub Actions).

---

## More templates

Browse 752 niche website and automation kits (static HTML from `$10`, Next.js from `$15`, n8n automations from `$20`):

**https://teamcaligex-eng.github.io/caligex-templates/**

Card checkout: https://whop.com/momentum-lab-4b5a