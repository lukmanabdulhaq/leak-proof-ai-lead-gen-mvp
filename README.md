# Leak-Proof AI Lead Gen Engine MVP

AI-powered lead generation automation built in **n8n** (free & self-hostable).

## Features demonstrated
- Configurable ICP targeting (industry, location, size)
- AI lead scoring (Groq + custom prompt)
- Slack sales handoff
- Personalized message generation (Groq)
- Human approval step via Slack
- Email sending via SendGrid

**Demo Video**  
Watch the full end-to-end run:  
https://youtu.be/wcLe2mY1Zpw

## How to Use
1. Self-host n8n (free via Docker: https://docs.n8n.io/hosting/installation/)
2. Import the workflow: Editor → ... → Import from File → select `leak-proof-lead-gen-mvp.json`
3. Add credentials:
   - Groq API key (for scoring & content)
   - Slack Bot token (chat:write scope)
   - SendGrid API key (sender must be verified)
4. Customize ICP in the "Config Set" node
5. Run manually or via Cron trigger

## Limitations in MVP
- Enrichment (email finding) is disabled — added later with customer Hunter.io / Clearbit key
- Emails may land in spam on fresh SendGrid trial accounts (normal — domain warm-up + authentication fixes this)

## Next Steps / For Customers
- Full enrichment + drip nurture + ROI dashboard
- Custom branding & deployment support
- Contact for paid setup / customization

Built during Ramadan 2026 – lukmanabdulhaq
