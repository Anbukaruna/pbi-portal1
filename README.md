# Charles & Keith Analytics Portal

A minimalist Power BI reports portal styled after the Charles & Keith brand aesthetic.

---

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page — hero section + two report cards |
| `report1.html` | Full-screen viewer — Charles Squad Report |
| `report2.html` | Full-screen viewer — PDG Charles Squad Report |

> **Important:** All three HTML files must stay in the **same folder**. The links between pages use relative paths (`href="report1.html"`) — moving files into subfolders will break navigation.

---

## Step 1 — Add Your Power BI Embed URLs

Before deploying, replace the placeholder URLs in the report viewer pages.

### How to get the embed URL from Power BI Service

1. Go to [app.powerbi.com](https://app.powerbi.com) and open the report
2. Click **File** → **Embed report** → **Website or portal**
3. In the dialog, find the iframe code — it looks like:
   ```
   <iframe src="https://app.powerbi.com/reportEmbed?reportId=abc123...&autoAuth=true" ...>
   ```
4. Copy **only the URL** inside `src="..."`

### Where to paste it

**For `report1.html` (Charles Squad Report):**
Open the file and find this line:
```
src="https://app.powerbi.com/reportEmbed?reportId=REPLACE_WITH_CHARLES_SQUAD_REPORT_ID&autoAuth=true&ctid=REPLACE_WITH_YOUR_TENANT_ID"
```
Replace the entire `src` value with your copied URL.

**For `report2.html` (PDG Charles Squad Report):**
Same process — find the `src` attribute and replace the placeholder with the PDG report embed URL.

---

## Step 2 — Deploy to SharePoint

### Option A — Document Library (Simplest)

1. Go to your SharePoint site
2. Navigate to **Site Contents** → **Site Assets** (or any document library)
3. Upload all three HTML files into the **same folder**
4. Click `index.html` to open it — SharePoint renders the HTML directly
5. Copy the URL from your browser and share it with your team

> **If the page shows a script warning or blank page**, see the "Enable Custom Script" section below.

### Option B — SharePoint Modern Page (Most Integrated)

1. Create a new SharePoint **modern page**
2. Add an **Embed** web part to the page
3. In the Embed web part settings, paste the SharePoint URL of `index.html` (from Site Assets)
4. The portal will render inside the SharePoint page — users stay within the SharePoint experience
5. Publish the page and share the SharePoint page URL with your team

---

## Enabling Custom Script (if pages appear blank)

SharePoint Online disables custom HTML/JavaScript by default on some tenants. To enable:

1. Go to the **SharePoint Admin Center** — [admin.microsoft.com](https://admin.microsoft.com) → **SharePoint**
2. Click **Settings** → scroll to the bottom and click **classic settings page**
3. Find the **Custom Script** section
4. Select **Allow users to run custom script on personal sites** and **Allow users to run custom script on self-service created sites**
5. Click **OK** — changes take up to **24 hours** to propagate

> **Alternative:** Use Option B (Embed web part) instead — the Embed web part wraps content in an iframe which bypasses the custom script restriction entirely.

---

## Updating Reports Later

To update descriptions, titles, or embed URLs:

1. Download the relevant HTML file from SharePoint
2. Edit it locally in any text editor (Notepad, VS Code, etc.)
3. Re-upload to the same SharePoint location, replacing the existing file

---

## Authentication Notes

- The portal requires **no separate login** — users access it via SharePoint where they are already authenticated with their Microsoft 365 account
- Power BI report iframes use `autoAuth=true` which picks up the existing M365 session automatically
- Viewers need a **Power BI Pro** or **Premium Per User** licence to view reports embedded via "Website or portal"
- If viewers don't have a Power BI licence, contact your Power BI admin about Premium capacity or Per User licensing

---

*Internal use only — Charles & Keith Analytics Portal*
