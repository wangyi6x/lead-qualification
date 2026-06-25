# delai-lead-qualification

n8n workflow template for AI-powered lead qualification in amoCRM.

Webhook from amoCRM (on lead stage change) → fetch lead & contact via REST → OpenAI research with web_search → JSON validation → OpenAI normalize to one of 4 tiers → write summary as note, tier as contact custom field.

**Use case:** automate manual lead triage in CRM. The manager used to spend 15–30 minutes per lead researching and classifying; the pipeline does the same in ~3 minutes.

> 📖 **Full write-up with screenshots and live demo (Russian):**
> [delai.agency/avtomatizacii/kvalifikaciya-lidov-amocrm](https://delai.agency/avtomatizacii/kvalifikaciya-lidov-amocrm/)
>
> What broke in the first version, why switching the model didn't help, and how we fixed it with a single validator node.

## What's included

- `workflow.json` — n8n workflow, 20 nodes. **Prompts redacted (NDA)** — replace `[промпт по NDA]` placeholders with your own.
- `.env.example` — configuration variables (OpenAI key, amoCRM token, subdomain, custom field ID).
- `docs/architecture.md` — node-by-node breakdown.

## Architecture

```
[amoCRM Webhook] ─ POST ─> [Extract Lead ID] ─> [Get Lead] ─> [Get Contact] ─> [Build Context]
                                                                                       │
        ┌──────────────────────────────────────────────────────────────────────────────┘
        ▼
[Is New Lead Stage?] ─no─> Skip
        │ yes
        ▼
[Build Prompt #1] ─> [OpenAI #1 Start (Deep Research)] ─> [Poll Until Done] ─> [Parse #1]
        │
        ▼
[Is OpenAI #1 Valid?] ─no─> Stop
        │ yes
        ▼
[OpenAI #2 Normalize] ─> [Parse #2] ─> [Is Type Allowed?] ─> [Save Note] + [Update Contact Field]
```

OpenAI #1 uses the `o4-mini-deep-research` model with `web_search` tool and async polling (`Poll Until Done` keeps the workflow alive for up to 20 minutes). OpenAI #2 normalizes the free-text classification into one of four allowed enum values.

## Why two OpenAI nodes, not one

Separation of concerns: #1 does open-ended research (read sources, build summary), #2 does deterministic classification with constrained output. A single combined prompt produced inconsistent enum values in our tests.

## How to use

1. **Import workflow.json** into n8n: Workflows → Import from File.
2. **Set up credentials:**
   - `openAiApi` (for OpenAI #2 Normalize node — uses native n8n OpenAI credential).
   - `httpHeaderAuth` for amoCRM (used by 4 HTTP nodes; header value: `Bearer <your-amocrm-long-token>`).
3. **Replace placeholders in node parameters:**
   - In all amoCRM HTTP URLs: `your-amocrm-subdomain` → your actual subdomain.
   - In OpenAI #1 Start node (HTTP Request): replace `Bearer sk-REPLACE_WITH_YOUR_OPENAI_KEY` in headers.
   - In Poll Until Done (Code node): replace `REPLACE_WITH_YOUR_OPENAI_KEY` in the `KEY` constant.
   - In Update Client Type On Contact: replace `field_id: 697355` with your custom field ID.
4. **Write your prompts.** Replace `[промпт по NDA]` placeholders in:
   - `Build Prompt #1` Set node — research prompt for OpenAI #1.
   - `OpenAI #2 Normalize` node — classification prompt that maps free-text output to one of 4 tiers.
5. **Configure amoCRM webhook** to POST on lead status change to `https://your-n8n/webhook/amocrm-new-lead`.
6. **Activate** the workflow.

## Security notes

⚠️ The original workflow had the OpenAI key hardcoded in two places (HTTP node headers and Code node `KEY` constant). This is **not recommended** — use n8n credentials instead. The template uses placeholder values; configure properly before running in production.

## License

MIT — see [LICENSE](LICENSE).

Built by [DelAI Agency](https://delai.agency).
