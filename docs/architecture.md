# Architecture

## Overview
This project uses a no-code automation architecture. Paystack handles donations, Make acts as the automation engine, Google Sheets stores donor records, Gmail delivers donor messages, and Telegram notifies the team.

This is a no-code workflow built around Make:

- Paystack captures the donation
- Make receives the successful payment event
- Make generates a discount code
- Google Sheets stores the donor record
- Gmail sends the thank-you message
- Telegram alerts the team

## Workflow Diagram

```text
[Donor]
   |
   v
[Paystack Donation Page]
   |
   v
[Make Webhook: Successful Payment]
   |
   v
[Set Variable: Generate Discount Code]
   |
   v
[Google Sheets: Add Donor Row]
   |
   v
[Gmail: Send Thank-You Email]
   |
   v
[Telegram: Internal Team Alert]
```

## Data Stored In Google Sheets

- donor ID
- full name
- email address
- phone number
- donation amount
- payment date and time
- discount code
- payment status
- payment reference
- payment channel
- country

## Why This Setup Works

- It is simple to launch without building a custom website.
- It keeps payment tracking and donor follow-up in one workflow.
- It is easy to maintain for a small team.
- Google Sheets acts as a simple CRM and donor database.
- The workflow can later be extended to WhatsApp Business API, a booking system, or a full dashboard.
