# Security And Privacy

This project is a public portfolio example of a Paystack donation automation workflow. It is documented in a way that shows secure handling practices without exposing live systems, real donor data, or operational secrets.

## Security Focus Of This Project

From a cybersecurity perspective, this project demonstrates a few important principles:

- separation of public documentation from private operational data
- use of placeholders instead of live identifiers in exported automation files
- protection of payment-related and donor-related information
- least exposure of third-party integration details
- basic secret hygiene for no-code workflows

This is not a penetration testing project and it should not be used to target, probe, or bypass the security of Paystack, Make, Google, Telegram, or any donor system.

## What Is Safe To Publish

The public repository may include:

- `automation/make/make-blueprint-sanitized.json`
- `samples/google-sheets-template.csv` with fake data only
- `.env.example` with dummy values only
- screenshots that do not reveal secrets, personal data, or internal account details

## What Must Never Be Committed

Do not push any of the following:

- Paystack secret keys
- live Make webhook URLs or webhook IDs
- Make connection IDs
- Google Sheets IDs, sheet URLs, or private sharing links
- Gmail credentials, app passwords, or session details
- Telegram bot tokens or chat IDs
- real donor names, emails, phone numbers, payment references, or donation history
- screenshots that show sensitive dashboards, inboxes, tokens, account IDs, or private conversations

## Privacy And Data Handling

- Donor data belongs in a private Google Sheet, not in the repository.
- Example files in this repo use fake or placeholder values only.
- The sanitized Make blueprint removes connection-specific values that would expose the live environment.
- Public screenshots should be reviewed before upload to make sure no personal or operational data is visible.

## Ethical Use

Because this project touches payment automation and contact data, ethical boundaries matter.

- Use this project only for systems and accounts you own or are authorized to manage.
- Do not use this workflow to collect, monitor, or store personal data without consent.
- Do not reuse the documented setup to impersonate a business, donor flow, or internal team.
- Do not test webhook endpoints, payment flows, bots, or connected services that you do not own or have permission to assess.
- If you discover an exposed secret or privacy issue while working on this project, rotate the secret, remove the exposure, and notify the affected owner if needed.

## Cybersecurity Note

For a cybersecurity professtional, the value of this project is not just that it automates a business task. It also shows that you understand:

- how sensitive data can leak through no-code tools
- why sanitized exports matter before publishing
- how third-party integrations expand attack surface
- why documentation should include privacy and responsible-use boundaries

## Before You Push

Review these files before publishing:

- `automation/make/make-blueprint-sanitized.json`
- `.env.example`
- `samples/google-sheets-template.csv`
- every image in `assets/`

If you tested with live data in Make, export a fresh sanitized blueprint before pushing.
