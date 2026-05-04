# Free API Resources for Fu Dog Media System

To keep the system at $0 during development, use these free tiers for your n8n integrations:

### 1. Database & SSOT
*   **Airtable (Free Tier):**
    *   1,000 records per base.
    *   Unlimited bases.
    *   Perfect for the State Machine logic.

### 2. Cognitive Engine (AI)
*   **Ollama (Local):**
    *   $0 cost (uses your GPU/CPU).
    *   Run Llama 3, Mistral, or Phi-3.
    *   n8n Node: `AI Agent` or `Ollama` node.
    *   Endpoint: `http://host.docker.internal:11434`.

### 3. SEO & Search Data (Alternatives to DataForSEO)
*   **SerpApi (Free Tier):** 100 free searches/month. Good for SERP analysis.
*   **DuckDuckGo Search (n8n Node):** Free unlimited web searches for context gathering.
*   **Google Search Console API:** Free (requires verified domain) for actual performance data.

### 4. Notifications (HITL Alerts)
*   **Slack / Discord (Webhooks):** $0. Perfect for "REVIEW REQUIRED" alerts.
*   **Telegram Bot API:** $0. Highly reliable for mobile alerts.

### 5. CRM & Delivery
*   **WordPress (Local/Self-hosted):** $0. Use the WP REST API for content injection.
*   **GoHighLevel (Existing):** Use your existing subscription if available.
*   **Mailchimp / SendGrid:** Free tiers for basic email automation.

### 6. Webhook Exposure (Local to Cloud)
*   **Cloudflare Tunnels (Free):** Most secure way to expose your local n8n to Airtable webhooks.
*   **ngrok (Free Tier):** 1 static domain, great for testing.

---
**Tip:** Focus on building the logic with Mock Data first. You can always swap a "Mock SEO Data" node for a "DataForSEO" node when you go live.
