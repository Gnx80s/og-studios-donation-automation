# OG Studios Donation Automation

This project is a simple Paystack donation automation system built with Make. When a donor pays through Paystack, the workflow logs the donor in Google Sheets, generates a discount code, sends a thank-you message through Gmail, and alerts the team in Telegram.

The repository is designed to be public, beginner-friendly, and safe to share. It includes a sanitized Make blueprint, setup instructions, a sample Google Sheets structure, and project-specific security notes.

## What This Project Does

- receives successful Paystack donation events in Make
- generates a unique discount code for each donor
- saves donor details to a Google Sheet
- sends an automated thank-you email
- sends an internal Telegram notification

## Workflow

```text
Paystack donation page
  -> Make webhook
  -> Discount code generator
  -> Google Sheets donor log
  -> Gmail thank-you email
  -> Telegram team alert
```

## Tools Used

- Paystack
- Make
- Google Sheets
- Gmail
- Telegram Bot

## Files You Will Use

- `automation/make/make-blueprint-sanitized.json` - public-safe Make scenario blueprint
- `samples/google-sheets-template.csv` - sample donor sheet structure with fake data
- `docs/setup-guide.md` - step-by-step setup instructions
- `docs/architecture.md` - high-level workflow overview
- `docs/troubleshooting.md` - quick fixes for common setup issues
- `SECURITY_AND_PRIVACY.md` - project-specific security and privacy notes

## Proof Of Work

The `assets/` folder includes project screenshots that show the workflow setup and test evidence. Keep only screenshots that do not expose live secrets, donor data, private email addresses, webhook URLs, chat IDs, or internal account details.

## Google Sheet Columns

Create a sheet named `OG Studios Donor Database` with these columns:

| Column | Header            |
| ------ | ----------------- |
| A      | ID                |
| B      | Full Name         |
| C      | Email             |
| D      | Phone Number      |
| E      | Amount            |
| F      | Date & Time       |
| G      | Discount Code     |
| H      | Status            |
| I      | Payment Reference |
| J      | Channel           |
| K      | Country           |

## Discount Code Format

The blueprint generates codes in this format:

```text
OG-###-XX#
```

Example:

```text
OG-482-AF7
```

## Repository Structure

```text
og-studios-donation-automation/
├── automation/
│   └── make/
│       └── make-blueprint-sanitized.json
├── assets/
│   ├── OG Flyer.png
│   ├── OG Logo.png
│   └── Screenshot files showing workflow proof
├── docs/
│   ├── architecture.md
│   ├── setup-guide.md
│   └── troubleshooting.md
├── samples/
│   └── google-sheets-template.csv
├── .env.example
├── .gitignore
├── LICENSE
├── README.md
└── SECURITY_AND_PRIVACY.md
```

## Public Repo Note

This repository should not contain live keys, webhook URLs, spreadsheet IDs, Telegram chat IDs, or real donor data. Review [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md) before pushing.
