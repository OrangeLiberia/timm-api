# Orange Liberia — TIMM API Documentation

> **Version:** 5.8.8 · **Generated:** November 2024 · **Environment:** Orange Liberia

## Overview

This repository contains the full documentation for the **TIMM (Telecom Integration & Merchant Management) API** system — Orange Liberia's REST-based API platform for subscriber management, merchant operations, agent services, and more.

## 🚀 Quick Start

### Interactive Explorer

Open [`api_explorer.html`](https://orangeliberia.github.io/timm-api/api_explorer.html) in any browser to:
- Browse documented APIs grouped by category
- Search APIs by name
- Fill in parameters interactively
- Generate `curl` commands instantly
- View success & error responses
- Switch between Production and Dev/Test environments

---

## 📁 Repository Structure

```
├── README.md                     ← This file
├── api_explorer.html             ← 🔥 Interactive API Explorer (open in browser)
├── general/
│   ├── introduction.md           ← System overview
│   ├── service_parameters.md     ← Production & Dev/Test endpoints
│   ├── pin_encryption.md        ← PINENC encryption and production certificate
│   ├── guidelines.md             ← Calling conventions & best practices
│   ├── authentication.md         ← Auth object documentation
│   ├── webhooks.md               ← Webhooks & callbacks guide
│   ├── sms_subscriber_webhook.md ← SMS & USSD subscriber webhook
│   └── acronyms.md               ← Acronym definitions
└── apis/
    ├── Authenticate_API_Token.md
    ├── PRV_Features_CallerRingBackTone.md
    ├── ... (individual endpoint documentation)
```

---

### Environments

| Environment | Base URL |
|-------------|----------|
| **Production** | `https://192.168.19.200:11003` |
| **Dev / Test** | `https://APIDEV.Orange.com.lr` |

### Authentication

Every API call requires authentication credentials, provided via one of these methods:

**JSON body:**
```json
{
  "auth": { "user": "your_username", "pwd": "your_password" }
}
```

**URL query string:**
```
?auth:user=your_username&auth:pwd=your_password
```

**HTTP Basic Authentication** is also supported.

---

## 📚 API Categories

| Category | Description | # APIs |
|----------|-------------|--------|
| `Authenticate` | Token-based authentication | 1 |
| `Admin` | Account validation, password change, permissions and Login/Logoff events | 5 |
| `PRV` | Provisioning — network features, access, packages | 8 |
| `Resource` | SIM and MSISDN status | 2 |
| `COMMON` | Currency utilities | 2 |
| `BlinkSky` | BlinkSky catalog and payment services | 2 |
| `CRM` | Subscriber registration, KYC, management | 27 |
| `Merchant` | Merchant balance, payments, bundles, utilities | 35 |
| `Agent` | Agent operations and services | 20 |
| `Subscriber` | Subscriber self-service operations | 70+ |
| `OrangeMoney` | OM fees, transactions, universal codes | 6 |
| `SIMREG` | SIM registration workflows | 6 |
| `DSTV` | DSTV customer services | 4 |
| `Satcon` | Satcon utilities | 4 |
| `OSE` / `SCHFEES` | School fees and accounts | 8 |
| `JungleEnergy` | JungleEnergy account and payment services | 4 |
| `DSTK` | Subscriber push notifications | 1 |
| `FlyTxt` | Inbound offers | 1 |
| `Invoicing` | Invoice totals and billing summaries | 2 |
| `Poll` | Polling and voting | 4 |
| `Event` | Event ticketing | 8 |
| `System` / `External` | Redirect utilities | 2 |

The [Admin account deployment guide](sql/admin-api/README.md) covers [account validation](apis/Admin_Account_Validate.md), [password change](apis/Admin_Account_Password_Change.md), [permissions](apis/Admin_Account_Permissions.md), [Login](apis/Admin_Account_Login.md), and [Logoff](apis/Admin_Account_Logoff.md). These routes are documented from the prepared SQL contract; target deployment and live HTTP behavior remain unverified. The explorer calculates its current catalog totals from its embedded entries.

---

## 📡 cURL Example

```bash
# Get subscriber balance (Dev/Test environment)
curl -k -X GET \
  "https://APIDEV.Orange.com.lr/TIMM/v1/Subscriber/Balance/OM?auth:user=api_user&auth:pwd=api_password&param:msisdn=0777777588"
```

---

## 🔒 Data Encryption

For PINENC parameters, see [PIN Encryption with CMS](general/pin_encryption.md) for the production certificate, public key, encryption format and OpenSSL/PowerShell examples. Download [timm_api.cer](certificates/timm_api.cer), or see [Service Parameters](general/service_parameters.md) for environment details.

---

## 📞 Standard Response Format

All APIs return a JSON response with the following base structure:

```json
{
  "exec_code": 0,
  "exec_msg": "Success",
  "resultset": { ... }
}
```

### Common Error Codes

| Code | Meaning |
|------|---------|
| `100` | Success With Warning |
| `200` | Success |
| `-1000` | System Exception / Body Parse Failed |
| `-1001` | API does not exist |
| `-1002` | Authorization failed |
| `-1003` | API Call is missing a parameter |
| `-100` | Subscriber not found / blocked |
| `-200` | Network Element error |

---

## 🔗 Related Resources

- See `general/guidelines.md` for the `System/Redirect` approach (for environments that don't support HTTP body on GET)
- See `general/webhooks.md` for async callback configuration
- See `general/sms_subscriber_webhook.md` for SMS and USSD subscriber webhook notifications

---

*Documentation auto-generated from TIMM API System Specification v5.8.8 (November 13, 2025)*
