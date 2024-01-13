# API Documentation: Check Balance

## Overview

The **Check Balance** API allows users to inquire about the balance associated with a gift card.

**Base URL:** `http://35.238.47.14/v3/checkBalance`

## Endpoint

### `/v3/checkBalance`

## Parameters

- `token` (Required): Authentication token for API access (get it from your checker BOT settings).
- `number` (Required): Credit card number to check the balance.
- `month` (Required): Expiry month of the credit card.
- `year` (Required): Expiry year of the credit card.
- `cvv` (Required): Card Verification Value (CVV) of the credit card.
- `request_timeout` (Optional): Request timeout seconds. This will inerrupt the request if it took longer than provided seconds.

- `telegram_additional_note` (Optional): Additional notes concatenate to response and sent to Telegram.
- `cache_response_seconds` (Optional): Number of seconds to cache the API response.
- `telegram_id_before_check` (Optional): Telegram Chat ID to send card details before the balance check. Note that in some cases if chat ID starting with minus sign (eg. -123456789), then you may need to add "100" after minus sign (eg. -100123456789)
- `telegram_id_after_check` (Optional): Telegram Chat ID after the card balance check. Note that in some cases if chat ID starting with minus sign (eg. -123456789), then you may need to add "100" after minus sign (eg. -100123456789)

## Example

```http
GET http://35.238.47.14/v3/checkBalance?token=XXXXXXXXXXX&number=4111111111111111&month=01&year=32&cvv=123&telegram_additional_note=AdditionalNode&cache_response_seconds=300&telegram_id_before_check=-1001400000000&telegram_id_after_check=-1001400000000
