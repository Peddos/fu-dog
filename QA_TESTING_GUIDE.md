# QA & Testing Guide: Fu Dog Media System

This guide ensures that your State-Driven Orchestration Engine is functioning perfectly across all three phases.

## 1. Environment Check
- [ ] **Docker:** Is the n8n container running? (`docker ps`)
- [ ] **Ollama:** Is the local AI service active? (`ollama list`)
- [ ] **Airtable:** Have you created the base using [AIRTABLE_SCHEMA.md](./AIRTABLE_SCHEMA.md)?
- [ ] **n8n:** Have you imported all 3 workflows?

## 2. Phase 1: Intake Test
1. Send a test `POST` request to your n8n Webhook URL.
   - Use a tool like Postman or the `curl` command below.
2. **Success Criteria:** 
   - A new record appears in the **Client Deliveries** table.
   - The status is set to `Intake Complete`.

```bash
curl -X POST http://localhost:5678/webhook/intake \
-H "Content-Type: application/json" \
-d '{"business_name": "Test Plumber", "niche": "Emergency Plumbing", "location": "Denver, CO"}'
```

## 3. Phase 2: Strategy Test
1. Manually trigger the Phase 2 workflow in n8n (or wait 1 minute for polling).
2. **Success Criteria:**
   - The record status moves to `Strategy: Generating` then `Strategy: REVIEW`.
   - The `SEO Strategy` and `Ads Structure` fields are populated with valid JSON.
   - **Child Records:** Check the **Website Pages** table. It should have automatically created rows for each page in the sitemap.

## 4. Phase 3: Assembly Test
1. In Airtable, change the status of your test record to `Strategy Approved`.
2. **Success Criteria:**
   - The record status moves to `Site: REVIEW`.
   - Each record in the **Website Pages** table now has `Page Content (HTML)` filled with marketing copy.
   - **CMS Sync:** Check your GHL/WordPress dashboard to ensure "Draft" pages were created.

---

## Troubleshooting "Perfect Design"
- **AI Output is cut off?** Increase the `Max Tokens` in your n8n AI node.
- **JSON is invalid?** Ensure you are using a high-quality model (GPT-4o or Llama 3 70B).
- **Webhooks not reaching n8n?** Verify your Cloudflare Tunnel/ngrok URL is correctly entered in Airtable.
