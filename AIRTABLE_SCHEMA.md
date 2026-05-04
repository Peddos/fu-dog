# Airtable Schema - Fu Dog Media SSOT

To ensure the n8n workflows function correctly, set up your Airtable Base with the following two tables.

## Table 1: Client Deliveries (The Master Record)

| Field Name | Type | Options / Notes |
| :--- | :--- | :--- |
| **Workflow Status** | Dropdown (Single Select) | `New Intake`, `Intake Complete`, `Strategy: Generating`, `Strategy: REVIEW`, `Content: Generating`, `Site: Assembly`, `QA Pending`, `PAUSED: Error`, `Live` |
| **Client ID** | Auto-number | Prefix: `FD-` (e.g., FD-001) |
| **Client Name** | Single line text | Name of the business/client. |
| **Contact Email** | Email | Primary client contact. |
| **Service Type** | Dropdown | `SEO`, `Ads`, `Web Build`, `Full Service` |
| **Intake Data** | Long text | Set to "Enable rich text" or keep as raw JSON. |
| **GHL Location ID** | Single line text | Store the GHL sub-account ID here. |
| **SEO Strategy** | Long text | AI-generated keyword JSON. |
| **Ads Structure** | Long text | AI-generated campaign JSON. |
| **Sitemap JSON** | Long text | AI-generated page structure. |

---

## Table 2: Website Pages (Child Records)

| Field Name | Type | Options / Notes |
| :--- | :--- | :--- |
| **Page Name** | Single line text | e.g., "Home", "Plumbing Services". |
| **Linked Client** | Link to Record | Link this to the `Client Deliveries` table. |
| **Page Type** | Dropdown | `Home`, `Service`, `Location`, `About`, `Contact` |
| **Meta Title** | Single line text | AI-generated SEO title. |
| **Meta Description** | Long text | AI-generated SEO description. |
| **Page Content (HTML)** | Long text | **Crucial:** Enable rich text or use for raw HTML injection. |
| **CMS Page ID** | Single line text | Store the WordPress/GHL Page ID here. |

---

### **Instructions:**
1. Create a new Airtable Base called **"Fu Dog Delivery System"**.
2. Add the tables and fields exactly as named above (Case-sensitive for n8n).
3. Copy your **Base ID** and **Personal Access Token (PAT)** for the next step.
