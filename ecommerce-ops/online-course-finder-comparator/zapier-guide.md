# Compare Coursera and Skillshare courses by topic with Zapier

Run **Online Course Finder & Comparator** (`trovevault/online-course-finder-comparator`) inside any Zap using **Webhooks by Zapier** (no custom code required).

- **Vertical:** E-Commerce Ops, Catalog & Margin
- **Actor Store Page:** https://apify.com/trovevault/online-course-finder-comparator?utm_source=zapier-guide&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=online-course-finder-comparator

## Step-by-Step Setup
1. **Trigger:** Choose your trigger app (Schedule by Zapier, New Google Sheet Row, New Shopify Order, or Webhook).
2. **Action:** Select **Webhooks by Zapier → Custom Request**.
3. **Method:** `POST`
4. **URL:** `https://api.apify.com/v2/acts/trovevault~online-course-finder-comparator/run-sync-get-dataset-items`
5. **Headers:**
   - `Authorization`: `Bearer YOUR_APIFY_TOKEN`
   - `Content-Type`: `application/json`
6. **Data (JSON Body):**
```json
{
  "topic": "AI agents",
  "learnerGoal": "Learn to build practical AI agent workflows for business automation",
  "platforms": [
    "coursera",
    "skillshare"
  ],
  "mustHaveCriteria": [
    "hands-on projects"
  ],
  "maxCoursesPerPlatform": 5
}
```
7. **Downstream:** Map the returned JSON array items into Slack, HubSpot, Airtable, or Google Sheets.
