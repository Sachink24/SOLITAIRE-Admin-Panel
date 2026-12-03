# AI Sales (Solitaire Finz Mart)

Vanilla HTML/CSS/JS pages, no build step. They use the same Supabase project as your Admin Panel (project ref `nbpvamrwzqrgoiwpadwc`) and the same login.

## Files
| File | What it is | Who can use it |
|---|---|---|
| index.html | Menu | everyone signed in |
| leads.html | Leads, follow-up plan, AI actions approval, lender match, documents, calls | staff (what they see follows Supabase RLS) |
| manager.html | AI Sales Manager chat | owner |
| pipeline.html | Origination pipeline tracker (read-only) | staff |
| revenue.html | Commission and payouts | owner |
| lenders.html | Lender criteria database | owner |
| voice-agent-script.md | Voice AI prompt, consent wording, webhook format (not a web page) | reference |

## Where to put it
Put the whole `ai-sales` folder inside your EXISTING Admin Panel repo (the one with GitHub Pages turned on), next to its index.html. Reasons:
- Login is stored in the browser per website address. Same site = same login, no second sign-in.
- A new separate repo works only if it is served from the same domain. If your Admin Panel uses a custom domain, a new repo would be a different address and would ask for a login again.
- Pages in the folder are then at: https://YOUR-SITE/ai-sales/ (for example https://sachink24.github.io/SOLITAIRE-Admin-Panel/ai-sales/ if that is your Admin Panel address).

## Upload on GitHub (web interface)
Computer:
1. Open your Admin Panel repo on github.com.
2. Add file > Upload files.
3. Drag the whole `ai-sales` folder from the unzipped download into the page. (Dragging the folder keeps the folder name.)
4. Write a message like "Add AI Sales pages", choose Commit directly to the main branch, and Commit changes.

Phone (folders cannot be uploaded):
1. In the repo, Add file > Create new file.
2. In the name box type `ai-sales/index.html` (typing the slash makes the folder).
3. Paste the file's contents, then Commit changes.
4. Repeat for leads.html, manager.html, pipeline.html, revenue.html, lenders.html, README.md and voice-agent-script.md.

## After upload
1. Wait about 1 minute for GitHub Pages to publish (repo Settings > Pages shows the address).
2. Open `.../ai-sales/` and sign in with your owner account.
3. Add a link to `ai-sales/index.html` in your Admin Panel menu.
4. If you ever see the page asking for a login each time, the page is on a different address than the Admin Panel. Move the folder into the Admin Panel repo.

## Already deployed in Supabase (nothing to upload for these)
Edge Functions: ai-followup-engine, ai-followup-send, lender-match, ai-sales-manager, voice-webhook.
Tables: lead_followups, lead_consent, ai_followup_actions, lender_criteria, lender_match_runs, document_checklist_items, commission_rates, commission_entries, call_logs.
Daily job: stuck-case alerts at 9:00 AM IST.

## Before real use (checklist)
1. Create the two WhatsApp templates in Meta (followup_docs_reminder, Utility; followup_reengage, Marketing), language English.
2. Enter real lender criteria (lenders.html) and commission rates (revenue.html).
3. Set the secret VOICE_WEBHOOK_SECRET in Supabase (Edge Functions > Secrets) before connecting any voice vendor.
4. Test with your own phone number first: run the AI scan, approve one draft, check it arrives.
5. The Supabase public (anon/publishable) key inside the pages is meant to be public. Never put the service-role key or any AI key in these files.
