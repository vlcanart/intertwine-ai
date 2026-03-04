# Intertwine AI Deliverables Hub
Static site hosted on Netlify at `ai.intertwineinteractive.com`.
## Structure
```
/index.html              ← Dashboard
/sow/[client]/index.html ← Statement of Work docs
/assessments/[client]/   ← Assessment docs
/netlify.toml            ← Netlify config (headers, redirects)
```
## Adding a new deliverable
1. Create a folder: `sow/client-name/`
2. Drop the branded HTML as `index.html` inside it
3. Uncomment and duplicate a card block in the root `index.html`
4. Push (or drag-drop deploy to Netlify)
## DNS
CNAME: `ai` → `intertwine-ai.netlify.app`
## Deployment
Connect this repo to Netlify, or drag-drop the folder into Netlify's deploy UI.
No build step needed — it's all static HTML.
