# Setup Guide

## 1. Create the Paystack Donation Page

1. Create a Paystack payment or donation page for OG Studios.
2. Make sure the form collects donor name, email, and phone number.
3. Allow custom amounts if you want donors to choose how much to give.

## 2. Create the Google Sheet

Create a spreadsheet named `OG Studios Donor Database` and add this header row:

```text
ID, Full Name, Email, Phone Number, Amount, Date & Time, Discount Code, Status, Payment Reference, Channel, Country
```

You can also start from `samples/google-sheets-template.csv`.

## 3. Import the Make Blueprint

1. Open Make and create a new scenario.
2. Import `automation/make/make-blueprint-sanitized.json`.
3. Reconnect each module to your own accounts.
4. Replace all placeholder values with your real webhook, sheet, and Telegram details inside Make.

## 4. Connect the Workflow

Update these parts after import:

- the custom webhook module
- the Google Sheets connection and spreadsheet selection
- the Gmail connection
- the Telegram bot connection and chat ID

## 5. Configure Paystack

Set your Make webhook URL as the Paystack webhook destination for successful payments.

Use the successful payment event:

```text
charge.success
```

## 6. Test the Automation

1. Click `Run once` in Make.
2. Make a small test donation.
3. Confirm that a new donor row appears in Google Sheets.
4. Confirm that the donor email includes a generated discount code.
5. Confirm that Telegram receives the internal notification.

## 7. Go Live

Turn the scenario on only after the full test passes. Make runs in the cloud, so the workflow continues without your computer staying online.
