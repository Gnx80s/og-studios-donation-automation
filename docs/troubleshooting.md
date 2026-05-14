# Troubleshooting

## Paystack Does Not Trigger Make

- Confirm the Make scenario is listening for a webhook.
- Confirm Paystack is sending the successful payment event to the correct webhook URL.
- Confirm the test payment actually completed successfully.

## Google Sheets Does Not Update

- Confirm the Google account connected in Make has access to the sheet.
- Confirm the sheet headers match the expected column order.
- Confirm the Google Sheets module points to the correct spreadsheet and tab.

## Discount Code Is Missing

- Confirm the discount code step runs before the Google Sheets and Gmail steps.
- Confirm the variable name is still `discount_code`.
- Confirm later modules map the generated value instead of hard-coded text.

## Gmail Does Not Send

- Confirm the Gmail connection in Make is active.
- Confirm the recipient email maps from the Paystack payload.
- Confirm the email body is valid HTML.

## Telegram Does Not Send

- Confirm the Telegram bot connection is active.
- Confirm the chat ID is your own value, not the placeholder from the sanitized blueprint.
- Confirm the bot has permission to message that chat.
