# Co-op Opportunity Assistant (n8n + Gemini)

An automation that reads my internship and co-op emails every morning, uses an AI model to pull out the details of each opportunity, and logs them in a Google Sheet so I can track where I applied.

## The problem
Co-op and internship opportunities arrive in my inbox from many sources (LinkedIn job alerts, university offices, companies). One LinkedIn alert can hold several jobs, the details are buried in long emails, and it is easy to miss one. I wanted one place that lists every opportunity, with the company, role, deadline and link, without copying anything by hand.

## How it works

```mermaid
flowchart LR
    A[Gmail Trigger<br/>once a day] --> B[Google Gemini<br/>extract + assess]
    B --> C[Code<br/>parse, split, clean links]
    C --> D[Google Sheets<br/>append row]
```

1. **Gmail Trigger** checks the inbox once a day for emails from the last 7 days whose subject mentions co-op, coop, internship or تدريب, or that come from LinkedIn job alerts.
2. **Google Gemini** reads each email and returns structured JSON for every opportunity in it: company, role, match percentage, deadline, a one-line reason in Arabic, missing skills and the job link.
3. **Code (JavaScript)** turns the model's answer into separate items (one per opportunity), skips any answer that is not valid JSON, drops anything that is not an opportunity, adds the date and a status, and cleans the links.
4. **Google Sheets** appends one row per opportunity to my log.

## Sheet columns
| Column | Meaning |
|---|---|
| date | Day the opportunity was logged |
| company | Company name as written in the email |
| role | Job or program title |
| match_percent | How many of the listed requirements my profile meets, or empty if the email lists none |
| deadline | Application deadline, or unknown |
| why | One-line reason in Arabic |
| missing_skills | Requirements I do not meet yet |
| job_link | Clean link to the job posting |
| status | Starts as "جديد" (new); I update it to applied or ignored |

## Design decisions
- **Honest scoring instead of a flattering one.** My first version gave a 95% to 100% match to a LinkedIn alert that listed no requirements at all. I tested the output, found the problem, and changed the rules: the model must list each requirement and compute the match as (met / total) x 100. If the email has no requirements, the match is left empty and the model must not assume I qualify.
- **No guessing.** If the company name is not clear in the email, the model writes "unknown".
- **One email, many opportunities.** LinkedIn alerts bundle several jobs. The model returns an array and the Code node splits it, so each job gets its own row.
- **Privacy: cleaning the links.** LinkedIn links in emails carry tracking parameters, including a one-time sign-in token (`otpToken`) that can open the account. The Code node cuts every link at `?`, so the sheet stores only the job page link.
- **Cost and limits.** The trigger runs once a day instead of every minute, which keeps executions low. Gemini's free tier is enough for this volume.

## The prompt
```text
You are a co-op opportunity assistant for a Computer Science student in Riyadh.
Her profile: <short profile: year, GPA, skills, certifications, availability>

Read the email below. If it is not a co-op or internship opportunity, set is_opportunity to false.
Return ONLY valid JSON, no other text:
{"is_opportunity": true or false, "company": "", "role": "", "match_percent": 0-100 or null,
 "deadline": "YYYY-MM-DD or unknown", "why": "one short sentence in Arabic",
 "missing_skills": "", "job_link": "the first job link in the email, or unknown"}
Rules:
- Be strict and honest. First list every requirement in the email, then check each one against her profile.
- match_percent = (requirements she meets / total requirements) x 100.
- missing_skills = the requirements she does not meet, comma separated.
- company = the company name exactly as written in the email. If it is not clear, write "unknown". Never guess.
- If the email does not list the job requirements, set match_percent to null and missing_skills
  to "requirements not in email". Never assume she matches.
Email subject: {{ $json.subject }}
Email text: {{ $json.text }}
```

## The Code node
```javascript
const out = [];
for (const item of $input.all()) {
  const raw = item.json.content?.parts?.[0]?.text ?? item.json.text ?? '';
  const clean = raw.replace(/```json|```/g, '').trim();
  let data;
  try {
    data = JSON.parse(clean);
  } catch (e) {
    continue;
  }
  if (!Array.isArray(data)) data = [data];
  for (const opp of data) {
    if (!opp.is_opportunity) continue;
    opp.job_link = (opp.job_link || '').split('?')[0];
    opp.date = new Date().toISOString().slice(0, 10);
    opp.status = 'جديد';
    out.push({ json: opp });
  }
}
return out;
```json|```/g, '').trim();
  let data = JSON.parse(clean);
  if (!Array.isArray(data)) data = [data];
  for (const opp of data) {
    if (!opp.is_opportunity) continue;
    opp.job_link = (opp.job_link || '').split('?')[0];
    opp.date = new Date().toISOString().slice(0, 10);
    opp.status = 'جديد';
    out.push({ json: opp });
  }
}
return out;
```

## Run it yourself
1. Import `workflow.json` into n8n (Workflows > Import from File).
2. Add your own credentials: Gmail (Google sign-in), Google Gemini (API key from Google AI Studio) and Google Sheets.
3. Create a Google Sheet with the columns above in the first row, and select it in the Google Sheets node.
4. Edit the profile in the prompt to your own.
5. Save and set the workflow to Active.

The exported workflow contains no API keys or passwords; each user connects their own accounts.

## Limitations
- LinkedIn alert emails do not include job requirements, so the match is often empty and I check the requirements from the link.
- The AI can still misread an email, so the sheet is a starting point and I review each row.
- Email text is sent to Google's Gemini API for processing.

## Future work
- **Human approval:** send me each new opportunity with "apply" and "ignore" buttons, and update the status from my answer.
- Skip opportunities that are already in the sheet (duplicate check by job link).
- Fetch the full job posting to score the match against real requirements.
- Move from n8n Cloud to a self-hosted n8n on Oracle Cloud (OCI).

## Tools
n8n, Gmail, Google Gemini API, JavaScript, Google Sheets.

## Author
Mayssm Nasser, Computer Science student at Princess Nourah bint Abdulrahman University (PNU), Riyadh.
