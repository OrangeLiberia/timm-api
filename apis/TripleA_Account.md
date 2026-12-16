# TripleA/Account

This method returns the TripleA account number, current package and expiration date for an account.

## Action Definition

| HTTP Verb | Description |
|-----------|-------------|
| `GET` | Allows for a caller to get TripleA account information |

## Endpoint URL

```text
/INT/v1/TripleA/Account
```

## Environments

| Environment | Base URL |
|-------------|----------|
| Production | `https://192.168.19.200:11003/INT/v1/TripleA/Account` |
| Dev/Test | `https://APIDEV.Orange.com.lr/INT/v1/TripleA/Account` |

## Authentication

Authentication credentials must be provided on every request, either as a JSON `auth` object in the body, as URL query parameters, or via HTTP Basic Authentication.

```json
{"auth": {"user": "<username>", "pwd": "<password>"}}
```

## Request Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `account` | `String` | ✅ Required | TripleA account identifier to query, for example `F000001`. Preserve the prefix and leading zeros |

Pass the account as `param:account` in the query string, or as `account` inside the JSON `param` object in a GET request body.

## Processing Rules

- Both expired and non-expired accounts can return `exec_code: 200`. `resultset.EXECTXT` describes the account's expiration status.
- `resultset.ACCOUNTNUMBER` is the returned account number; it can differ from the account identifier supplied in the request.
- Always inspect `exec_code`. An HTTP `200` response can contain `exec_code: -1004` with the message `Error` and no `resultset`.

## Response Fields

> Result type: **Single Object**

| Field | Type | Description |
|-------|------|-------------|
| `exec_code` | `Integer` | Execution code; `200` indicates a successful lookup |
| `exec_msg` | `String` | Execution message |
| `resultset` | `Object` | Account information on success; absent in the supplied error response |
| `resultset.EXECTXT` | `String` | Account status message: `User's account is not expired` or `User's account is expired` in the supplied responses |
| `resultset.ACCOUNTNUMBER` | `String` | Account number returned by TripleA |
| `resultset.CURRENTPACKAGE` | `String` | Current package name |
| `resultset.EXPIRATIONDT` | `Date String` | Account expiration date in `YYYY-MM-DD` format |

## Responses

Account identifiers in the examples are synthetic.

### GET — Account is not expired

**Success Response (HTTP `200`, `exec_code: 200`):**

```json
{
  "exec_code": 200,
  "exec_msg": "Success",
  "resultset": {
    "EXECTXT": "User's account is not expired",
    "ACCOUNTNUMBER": "A000000001",
    "CURRENTPACKAGE": "Orange Fiber 15",
    "EXPIRATIONDT": "2026-12-23"
  }
}
```

### GET — Account is expired

**Success Response (HTTP `200`, `exec_code: 200`):**

```json
{
  "exec_code": 200,
  "exec_msg": "Success",
  "resultset": {
    "EXECTXT": "User's account is expired",
    "ACCOUNTNUMBER": "A000000002",
    "CURRENTPACKAGE": "Orange Fiber 15",
    "EXPIRATIONDT": "2026-11-18"
  }
}
```

### GET — Request failed

**Error Response (HTTP `200`, `exec_code: -1004`):**

```json
{
  "exec_code": -1004,
  "exec_msg": "Error"
}
```

## Error Codes

| Code | Description |
|------|-------------|
| `200` | Account information returned successfully, including expired accounts |
| `-1004` | Request failed; the returned message is `Error` |

## cURL Examples

### GET — Account in the query string

```bash
curl --request GET \
  "https://APIDEV.Orange.com.lr/INT/v1/TripleA/Account?auth:user=api_user&auth:pwd=api_password&param:account=F000001" \
  --header "Accept: application/json"
```

### GET — Account in a JSON body

```bash
curl --request GET \
  "https://APIDEV.Orange.com.lr/INT/v1/TripleA/Account" \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data '{
    "auth": {
      "user": "api_user",
      "pwd": "api_password"
    },
    "param": {
      "account": "F000002"
    }
  }'
```
