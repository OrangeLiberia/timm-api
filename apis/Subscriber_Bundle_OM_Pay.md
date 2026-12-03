# Subscriber/Bundle/OM/Pay

This method will allow a subscriber to purchase a Bundle using his Orange Money account.

## Action Definition

| HTTP Verb | Description |
|-----------|-------------|
| `POST` | Allows for a Subscriber to activate and pay through the OM wallet |

## Endpoint URL

```
TIMM/v2/Subscriber/Bundle/OM/Pay
```

## Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://192.168.19.200:11003/TIMM/v2/Subscriber/Bundle/OM/Pay` |
| Dev/Test   | `https://APIDEV.Orange.com.lr/TIMM/v2/Subscriber/Bundle/OM/Pay` |

## Authentication

Authentication credentials must be provided on every request, either as a JSON `auth` object in the body, as URL query parameters, or via HTTP Basic Authentication.

```json
{"auth": {"user": "<username>", "pwd": "<password>"}}
```

## Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `MSISDN` | `String` | ✅ Required | Payer Phone Number on whose account the money should be deducted. Phone number can have a size of either 10 or 12 digits, according to the following formats: 077xxxxxx Or 23177xxxxxxx Or, if pseudonymization is enabled for the connection, encrypted X-MSISDN header can be passed in directly. |
| `Currency` | `EnumString` | ✅ Required | Identification of Wallet being charged: - USD, LD PayerPIN OR |
| `BundleID` | `String` | ✅ Required | Bundle Identification that should be activated. Bundle list |
| `BundleZone` | `String` | ✅ Required | Bundle Zone Identification |
| `RecipentMSISDN` | `String` | ⬜ Optional | Recipient Phone Number on whose account the Bundle should be activated on. Phone number can have a size of either 10 or 12 digits, according to the following formats: 077xxxxxx Or 23177xxxxxxx Or, if pseudonymization is enabled for the connection, encrypted X-MSISDN header can be passed in directly. |
| `ExternalID` | `String` | ⬜ Optional | Reference’s to unique id of the caller transaction |
| `WALLET` | `EnumString` | ⬜ Optional | Defines in what Wallet the action should take place: MAIN, BONUS/LOYALTY, COMMISSION, SUSPENSE, BUSINESS. Default: MAIN |

## Mock Responses

### POST — Allows for a Subscriber to activate and pay through the OM wallet

**Success Response (`exec_code: 0`):**
```json
{
  "exec_code": 0,
  "exec_msg": "Success",
  "resultset": {
    "transactionid": "TXN20241107123456",
    "status": "Completed",
    "amount": "100.00",
    "currency": "LRD"
  }
}
```

**Error Response:**
```json
{
  "exec_code": -1004,
  "exec_msg": "Execution failed"
}
```

## Error Codes

| exec_code | internal_code | Description |
|-----------|---------------|--------|
| `100` | | Success With Warning |
| `200` | | Success |
| `-1003` | | API Call is missing a parameter |
| `-1004` | | API Call execution failed |
| `-1005` | | API Call execution partial failed |
| `-1110` | | Invalid PIN |
| `-1111` | | Invalid PIN for Technical Wallet |
| `-1115` | | API Call parameter is invalid |
| `-1116` | | Missing Configurations |
| `-2000` | | General Error / Execution Error|
| `-3005` | `BC_0005` | No offer found according to offer code [The input offer code]. |
| `-3007` | `BC_0007` | Parameters is invalid, additionalOffer[0].operType Activate flag can only be A or M or D. |
| `-3007` | `BC_0007` | Parameters is invalid, chargeFlag Charge flag can only be 0 or 1 OR NotificationFlag Notification flag can only be 0 or 1. |
| `-3008` | `BC_0008` | No feature found according to feature code [WCT_OFFER_LEVEL1111]. |
| `-3014` | `BC_0014` | The additional offer [CUG Data Bonus_9_30_800] is not under the main offer [B2C_Prepaid_Liberia General] OR The offer [IDD China] does not allow duplicate order. |
| `-3015` | `BC_0015` | An exception occurred while calling the interface. The possible cause of the exception is [the date string 222333334 is not matching format]. |
| `-3016` | `BC_0016` | The subscriber does not order the offer [IDD China]. |
| `-3017` | `BC_0017` | Balance is not enough. |

## cURL Examples

### POST — Allows for a Subscriber to activate and pay through the OM wallet

```bash
curl -k -X POST \
  "https://APIDEV.Orange.com.lr/TIMM/v2/Subscriber/Bundle/OM/Pay" \
  -H "Content-Type: application/json" \
  -d '{
  "auth": {
    "user": "api_user",
    "pwd": "api_password"
  },
  "param": {
    "MSISDN": "0777777588",
    "Currency": "LRD",
    "BundleID": "ID-001234",
    "BundleZone": "<BundleZone>",
    "RecipentMSISDN": "0777777588",
    "ExternalID": "ID-001234",
    "Wallet": "<Wallet>"
  }
}'
```
