# API Documentation: Check Balance

## Overview

The **Check Balance** API allows users to inquire about the balance associated with a gift card.

**Base URL:** `https://bot.pc.am/v3/checkBalance`

## Endpoint

### `/v3/checkBalance`

## Request Parameters

- `token` (Required): Authentication token for API access (get it from your checker BOT settings).
- `number` (Required): Credit card number to check the balance.
- `month` (Required): Expiry month of the credit card.
- `year` (Required): Expiry year of the credit card.
- `cvv` (Required): Card Verification Value (CVV) of the credit card.
- `request_timeout` (Optional): Request timeout seconds. This will interrupt the request if it took longer than provided seconds.
- `telegram_additional_note` (Optional): Additional notes concatenate to response and sent to Telegram.
- `cache_response_seconds` (Optional): Number of seconds to cache the API response.
- `telegram_id_before_check` (Optional): Telegram Chat ID to send card details before the balance check. Note that in some cases if chat ID starting with minus sign (eg. -123456789), then you may need to add "100" after minus sign (eg. -100123456789). Use "me" to send to your own telegram account.
- `telegram_id_after_check` (Optional): Telegram Chat ID after the card balance check. Note that in some cases if chat ID starting with minus sign (eg. -123456789), then you may need to add "100" after minus sign (eg. -100123456789). Use "me" to send to your own telegram account.
- `screenshot` (Optional): Set to 1 to request a screenshot of the balance check page.
- `screenshot_jpeg_quality` (Optional): JPEG quality for screenshot (default: 90).
- `screenshot_box_size` (Optional): Screenshot box size in pixels (default: 800).

## Example Request

```http
GET https://bot.pc.am/v3/checkBalance?token=XXXXXXXXXXX&number=4111111111111111&month=01&year=32&cvv=123&telegram_additional_note=AdditionalNote&cache_response_seconds=300&telegram_id_before_check=-1001400000000&telegram_id_after_check=-1001400000000
```

## Response Format

All responses are returned in JSON format.

### Success Response (status: "OK")

```json
{
  "status": "OK",
  "remaining_bot_credit": 100.50,
  "data": {
    "balance": 50.00,
    "initial_balance": 100.00,
    "transaction_history": "Transaction details...",
    "card": {
      "number": "4111111111111111",
      "month": "01",
      "year": "32",
      "cvv": "123"
    },
    "website": "vanillagift",
    "card_status": "Active",
    "message": "Card is active",
    "meta": {},
    "currency": "USD",
    "image_base64": "base64_encoded_screenshot..."
  }
}
```

### Response Fields Description

#### Success Response Fields

- `status` (string): Request status indicator. Value: `OK` when card balance checked successfully.
- `remaining_bot_credit` (number): Your remaining API credit balance after this request.
- `data` (object): Card and balance information containing:
  - `balance` (number): Current balance available on the card.
  - `initial_balance` (number): Original balance when card was first issued or activated.
  - `transaction_history` (string): Transaction history details if available from the card provider.
  - `card` (object): Card details:
    - `number` (string): Card number.
    - `month` (string): Expiry month.
    - `year` (string): Expiry year.
    - `cvv` (string): CVV code.
  - `website` (string): Website/provider used to check the balance (e.g., "vanillagift", "mybalancenow").
  - `card_status` (string): Card status as reported by the checking website.
  - `message` (string): Additional message or notes from the balance check process.
  - `meta` (object): Additional metadata from the check (provider-specific information).
  - `currency` (string): Currency of the balance (e.g., "USD").
  - `image_base64` (string): Base64 encoded screenshot if requested via `screenshot=1` parameter.

### Error Responses

#### Authentication Errors

**Invalid Token**
```json
{
  "status": "WRONG_API_TOKEN"
}
```

**Insufficient Credit**
```json
{
  "status": "INSUFFICIENT_CREDIT"
}
```

**Rate Limit Exceeded**
```json
{
  "status": "RATE_LIMIT",
  "error_message": "Limit per minute exceed 10"
}
```

#### Input Validation Errors

**Wrong Input Format**
```json
{
  "status": "WRONG_INPUT",
  "error_message": "Card info you have entered is not in valid form"
}
```

**No Card Details Found**
```json
{
  "status": "NO_CARD_DEAILS_FOUND",
  "error_message": "Card info you have entered is wrong or expired"
}
```

**Unsupported Card BIN**
```json
{
  "status": "UNKNOWN_CARD_BIN",
  "error_message": "This BIN is not supported yet"
}
```

#### Card Status Errors

**Corrupted Card**
```json
{
  "status": "CORRUPTED_CARD",
  "error_message": "Card is corrupted",
  "remaining_bot_credit": 100.50,
  "data": {
    "card": {
      "number": "4111111111111111",
      "month": "01",
      "year": "32",
      "cvv": "123"
    },
    "website": "vanillagift",
    "card_status": "Corrupted",
    "message": "Card data is corrupted",
    "meta": {},
    "currency": "USD",
    "image_base64": ""
  }
}
```

**Registered Card**
```json
{
  "status": "REGISTERED_CARD",
  "error_message": "Seems card is registered by owner",
  "remaining_bot_credit": 100.50,
  "data": {
    "card": {
      "number": "4111111111111111",
      "month": "01",
      "year": "32",
      "cvv": "123"
    },
    "website": "vanillagift",
    "card_status": "Registered",
    "message": "Card requires authentication",
    "meta": {},
    "currency": "USD",
    "image_base64": ""
  }
}
```

**Invalid Card**
```json
{
  "status": "INVALID_CARD",
  "error_message": "Seems card is invalid. Warning, recheck may burn the card",
  "remaining_bot_credit": 100.50,
  "data": {
    "card": {
      "number": "4111111111111111",
      "month": "01",
      "year": "32",
      "cvv": "123"
    },
    "website": "vanillagift",
    "card_status": "Invalid",
    "message": "Card not recognized",
    "meta": {},
    "currency": "USD"
  }
}
```

#### Processing Errors

**Failed Check**
```json
{
  "status": "FAILED",
  "error_message": "Fail to check card balance, please try again"
}
```

**Timeout**
```json
{
  "status": "TIMEOUT",
  "error_message": "Could not check card balance, please try again"
}
```

**Unknown Error**
```json
{
  "status": "UNKNOWN_ERROR",
  "error_message": "Unknown error occured, please contact administration."
}
```

### Error Response Status Codes

- `WRONG_API_TOKEN`: Invalid or missing authentication token (32 characters required).
- `INSUFFICIENT_CREDIT`: Not enough credit balance to perform the check.
- `RATE_LIMIT`: API request limit exceeded per minute. Includes `error_message` with specific limit details.
- `WRONG_INPUT`: Card information format is invalid or multiple cards detected.
- `NO_CARD_DEAILS_FOUND`: Card details could not be parsed or card is expired.
- `UNKNOWN_CARD_BIN`: Card BIN (Bank Identification Number) is not supported by the system.
- `CORRUPTED_CARD`: Card data appears to be corrupted. Includes partial `data` object.
- `REGISTERED_CARD`: Card appears to be registered by the owner and requires additional authentication. Includes partial `data` object.
- `INVALID_CARD`: Card is invalid or not recognized. **Warning**: Rechecking may burn the card. Includes partial `data` object without balance information.
- `FAILED`: Failed to check balance due to technical issues. Retry recommended.
- `TIMEOUT`: Request exceeded the specified timeout limit. Retry recommended.
- `UNKNOWN_ERROR`: An unexpected error occurred. Contact support if persistent.

### Error Response Fields

- `status` (string): Error status code (see status codes above).
- `error_message` (string): Human-readable error description (present in most error cases).
- `remaining_bot_credit` (number): Your remaining API credit balance (may be present in some errors).
- `data` (object): Partial card data (present in card status errors: `CORRUPTED_CARD`, `REGISTERED_CARD`, `INVALID_CARD`). Note that balance information is excluded for `INVALID_CARD` status.

## Notes

- API requests are rate-limited per user per minute. Check your plan limits.
- Each successful check consumes 1 credit from your balance.
- Cached responses (when using `cache_response_seconds`) may be returned instantly and reference previous checks.
- Screenshots are optional and may increase response time.
- For Telegram notifications, chat IDs starting with minus sign may require adding "100" after the minus (e.g., `-123456789` becomes `-100123456789`).
- Use `telegram_id_before_check=me` or `telegram_id_after_check=me` to send notifications to your own Telegram account.
- Invalid cards should not be rechecked repeatedly as this may "burn" the card.

## Support

For issues or questions, please contact the administration or check your checker BOT settings for proper token configuration.

