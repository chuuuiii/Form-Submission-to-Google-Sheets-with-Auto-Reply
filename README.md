# Form Submission to Google Sheets with Auto-Reply

An n8n workflow that takes a form submission, saves it as a new row in Google Sheets, and sends the visitor an automatic confirmation email.

> **Status:** working project, built to practice triggers, writing to Google Sheets, and sending email in n8n.

![Workflow canvas](FormSubmission.png)

## What it does

When someone submits the form, the workflow:

1. Receives the name, email, and message
2. Adds a new row to a Google Sheet, with a timestamp
3. Sends the person an automatic reply, so they know their message arrived

The sheet becomes a simple list of contacts and leads that you can sort, filter, and share.

## Example auto-reply

```
Subject: Thanks for your message, {{name}}!

Hi {{name}},

Thank you for reaching out. I received your message and will get back to you within 1 to 2 business days.

Here's what you sent:
"{{message}}"

Best regards,
YOUR-NAME
```

## How it works

```mermaid
flowchart LR
  A["Form Trigger<br/>name, email, message"] --> B["Google Sheets<br/>append row"]
  B --> C["Gmail<br/>send auto-reply"]
```

## Nodes used

| Node | Purpose |
|---|---|
| Form Trigger | Shows a hosted form and starts the workflow on each submission |
| Google Sheets (Append Row) | Saves the submission with a timestamp |
| Gmail (Send) | Sends the confirmation to the address the person entered |

## Setup

1. **Credentials in n8n:** Google Sheets OAuth2 and Gmail OAuth2.
2. **Google Sheet:** create a tab with these headers in row 1, spelled exactly: `timestamp`, `name`, `email`, `message`.
3. **Form fields:** in the Form Trigger node, add three fields: Name (text), Email (email), and Message (textarea). Make them required.
4. **Auto-reply:** edit the subject and text in the Gmail node, and put your own name at the end.
5. **Import:** in n8n choose **Workflows → ⋯ → Import from file** and select `workflow.json`, then select your own credentials on each node.

## Test and activate

1. Click **Execute workflow**, open the form's **Test URL**, and submit a test entry with your own email.
2. Check that a new row appears in the sheet and the reply arrives in your inbox.
3. Turn the workflow **Active** and use the **Production URL** of the form from then on.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| The row isn't saved, or columns are empty | The sheet headers don't match the field names exactly |
| No email arrives | The Gmail credential needs to be reconnected, or the message went to spam |
| The form says the URL isn't registered | The workflow isn't active, or you're using the Test URL after it has run once |

## Notes

- **Privacy:** the sheet holds names and email addresses, so keep it private and collect only what you need.
- **Spam:** a public form can attract junk. Making the fields required and, if you embed the form on your own site, adding a hidden spam-trap field helps.
- **Sending limits:** a regular Gmail account has a daily sending limit, which is fine for a small form.

## Ideas for next steps

- [ ] Check that the email address is valid before replying
- [ ] Send yourself a Telegram alert for every new submission
- [ ] Add a `status` column (new, replied, closed) that you update from the sheet

## What this project shows

- Receiving data through a trigger and writing it to a spreadsheet
- Building a personalized automatic email from the submitted data
- Matching data fields to sheet columns correctly

## Author

Built by **Rajahmuden Dalaten**, Data x AI Automation Specialist.

[Portfolio](https://YOUR-PORTFOLIO) · [LinkedIn](https://YOUR-LINKEDIN)
