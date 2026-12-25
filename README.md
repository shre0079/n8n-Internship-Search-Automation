# Internship Finder (n8n)

Finds DevOps, backend, platform, SRE and cloud internships, scores each one from 0 to 100 and emails you the new matches as a CSV.

## How it works

1. Runs a list of searches and joins repeated listings.
2. Skips jobs already saved in your Google Sheet.
3. Drops titles from other fields, senior roles and blocked companies.
4. Reads each remaining description and scores it on matching skills.
5. Rejects jobs that ask you to pay, are closed, or need years of experience.
6. Emails the matches, plus a second CSV of what was left out and why.

## Quick setup checklist

### 1. Import
- [ ] In n8n, import `workflow.json` as a new workflow.

### 2. Credentials

| Credential in n8n | Used by | Notes |
|---|---|---|
| Google Sheets OAuth2 | `Read Seen Jobs`, `Commit to Sheet (Google Sheets)` | Needs edit access to your sheet |
| SMTP | `Send Email with Attachment`, `Alert Email (on failure)` | Gmail needs an app password |

### 3. Google Sheet template
- [ ] Create a Google Sheet with a tab named `SentJobs`.
- [ ] Import `sheet-template.csv` into that tab, or leave it empty. The headers are added on the first run.

| Column | What it holds |
|---|---|
| ListingID, AllListingIDs | Used to spot jobs already handled |
| Title, Company, Location, DatePosted, ApplyLink | Job details |
| MatchScore, RoleCategory | How it was scored |
| Status | `sent` or `left out` |
| SentOn | When it was processed |

### 4. Settings
Open `Set Keywords & Config`:

| Setting | Required | What to put |
|---|---|---|
| `googleSheetId` | Yes | The code between `/d/` and `/edit` in the sheet's address |
| `emailFrom` | Yes | The address your SMTP account sends from |
| `emailTo` | Yes | Where to send the results |
| `sheetTabName` | No | Default `SentJobs` |
| `timeZone` | No | Default `Asia/Kolkata` |
| `searches`, `locations` | No | What and where to search |
| `minScore` | No | Default 50. Use 65 for fewer, stronger matches |
| `blockedCompanies` | No | Companies to always skip |

- [ ] Replace the two `example.com` addresses in `Alert Email (on failure)`.

### 5. Environment variables
None. Passwords and tokens stay in n8n credentials, and everything else is in the config node.

### 6. First run
- [ ] Set `pagesPerSearch` to 1, keep two searches, and execute the workflow.
- [ ] Check the email and the sheet, then restore your settings. A full run takes roughly 10 to 15 minutes.

## Good to know
- It starts by hand. Add a Schedule Trigger to run it automatically. Failure alerts work only for automatic runs.
- If a page layout changes, the run may stop with "No job cards found".

## Use responsibly
LinkedIn's terms do not allow scraping. You are responsible for how you use this workflow. Keep the delay between requests, use it only for your own job search, and check every job on the company's own site. This project is not connected to LinkedIn or n8n.
