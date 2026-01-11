# AI-agent

# n8n Recruiter Email Agent —

A small n8n workflow that reads incoming emails, detects if they are from a recruiter, and logs recruiter emails to an Excel sheet (OneDrive Excel or Google Sheets).

## Prerequisites
- n8n (cloud, self-hosted, or desktop)
- Email account with IMAP (or n8n email trigger)
- Excel on OneDrive or a Google Sheet to store results
- (Optional) OpenAI API key for an AI classifier

## Quick setup (5 steps)
1. Import or create the workflow in n8n.
2. Add and test Email Trigger (IMAP / Gmail) credential.
3. Add Excel (OneDrive) or Google Sheets credential and create a workbook + worksheet.
4. Add a classifier node:
   - Simple: a Function node with keyword rules (example below).
   - Optional: HTTP Request node to call OpenAI for higher accuracy.
5. Connect an Append/Update row node to write recruiter emails into the sheet.

## Suggested Excel columns
- id (UUID)
- received_at
- from_name
- from_email
- subject
- body_preview
- recruiter (Yes/No)
- confidence (0.0–1.0)
- matched_keywords
- processed_at
- notes

## Minimal n8n node flow
1. Email Trigger (new email)
2. Set / Function (normalize fields, preview body, id)
3. Function (rule-based classifier OR call AI)
4. IF (is recruiter?)
5. Excel / Google Sheets (append or update row)
6. Optional: Move/label email or notify

## Simple rule-based classifier (put in a Function node)
```js
const keywords = ["recruiter","talent","headhunt","opportunity","jobs","hiring"];
const from = (item.json.from_email||"").toLowerCase();
const subj = (item.json.subject||"").toLowerCase();
const body = (item.json.body||"").toLowerCase();
let matches = keywords.filter(k => from.includes(k) || subj.includes(k) || body.includes(k));
const score = Math.min(1, 0.4 + matches.length*0.2);
item.json.isRecruiter = score >= 0.6;
item.json.confidence = score;
item.json.matched_keywords = matches.join(",");
return items;
```

## Testing
- Send a clear recruiter email, a personal email, and an ambiguous email.
- Watch the workflow run and check the sheet for correct rows.
- Adjust keywords or AI threshold to reduce false positives/negatives.

## Privacy
Email content may contain PII. Don’t send sensitive emails to external APIs unless you’re comfortable with that sharing.

That's it — import, wire credentials, and run.
