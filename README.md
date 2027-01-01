# LinkedIn Comment Assistant

Finds AI/ML posts in my LinkedIn feed and drafts a comment for each one.
Nothing is posted until I approve the draft by replying to an email.

## How it works

```
Fetch feed -> Filter (Groq) -> Draft (Claude) -> Approval email -> Post to LinkedIn -> Log to Google Sheets
```

| Step | Script | What it does |
| --- | --- | --- |
| Fetch | `src/linkedin_fetcher.py` | Reads up to 30 feed posts, skips ones already seen, keeps those with AI keywords |
| Filter | `src/relevance_filter.py` | Asks a Groq-hosted Llama model if the post is really about AI/ML, and labels its type |
| Draft | `src/comment_generator.py` | Asks Claude for a 2-4 sentence comment |
| Ask | `src/gmail_sender.py` | Emails the post and the draft for approval |
| Act | `src/gmail_poller.py` | Reads the replies and acts on them |
| Post | `src/linkedin_poster.py` | Sends the comment to LinkedIn, at most 10 per day |
| Log | `src/sheets_logger.py` | Adds one row per decision to a Google Sheet |
| Token check | `src/token_manager.py` | Sends a warning email when the LinkedIn token has 5 days or less left |

## Approving a comment

| Reply | Result |
| --- | --- |
| `YES` | Posts the draft |
| `NO` | Rejects it |
| Any other text | Posts that text instead of the draft |
| No reply within 24 hours | The draft expires at the next check and is not posted |

## Setup

1. Fork or clone the repo.
2. Add these as GitHub Actions secrets (Settings > Secrets and variables > Actions). Never commit real values.

| Secret | Used for |
| --- | --- |
| `LINKEDIN_LI_AT`, `LINKEDIN_JSESSIONID` | Reading the feed |
| `LINKEDIN_ACCESS_TOKEN`, `LINKEDIN_PERSON_URN` | Posting comments |
| `LINKEDIN_TOKEN_ISSUE_DATE` | Token expiry warning, as `YYYY-MM-DD` |
| `GROQ_API_KEY` | Filtering posts |
| `ANTHROPIC_API_KEY` | Drafting comments |
| `GMAIL_SENDER_ADDRESS`, `GMAIL_SENDER_APP_PASSWORD` | Sending approval emails and reading replies |
| `GMAIL_RECEIVER_ADDRESS` | The inbox that gets the approval emails |
| `GOOGLE_SHEETS_CREDENTIALS`, `GOOGLE_SHEET_ID` | Logging (service account JSON and sheet ID) |

3. Change the persona in `src/comment_generator.py` to your own.

## Running it

Automatic schedules are turned off. Both workflows are started by hand from the **Actions** tab:

1. **Fetch and Queue Posts** finds posts, drafts comments and sends the approval emails. It skips the run if the time saved in `data/next_run.txt` has not passed yet.
2. **Poll Gmail Approvals** reads the replies, posts approved comments and logs them.

State between runs is kept as JSON files in `data/`.

## Limitations

The feed is read with the unofficial `linkedin-api` package and browser cookies. This can stop working at any time and may go against LinkedIn's terms, so treat this as a personal experiment.
