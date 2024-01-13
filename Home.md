# API Documentation: Check Balance

## Overview

The **Check Balance** API allows users to inquire about the balance associated with a credit card.

**Base URL:** `http://35.238.47.14/v3/checkBalance`

## Endpoint

### `/v3/checkBalance`

## Parameters

- `token` (Required): Authentication token for API access.
- `number` (Required): Credit card number to check the balance.
- `month` (Required): Expiry month of the credit card.
- `year` (Required): Expiry year of the credit card.
- `cvv` (Required): Card Verification Value (CVV) of the credit card.
- `telegram_additional_note` (Optional): Additional notes for Telegram integration.
- `cache_response_seconds` (Optional): Number of seconds to cache the API response.
- `telegram_id_before_check` (Optional): Telegram ID before the balance check.
- `telegram_id_after_check` (Optional): Telegram ID after the balance check.

## Example

```http
GET http://35.238.47.14/v3/checkBalance?token=ccdadf28b0045cdddc9e3baf44f59249&number=4611260093936113&month=06&year=26&cvv=951&telegram_additional_note=TESTTEST&cache_response_seconds=800000&telegram_id_before_check=-1001400684096&telegram_id_after_check=-1001400684096
