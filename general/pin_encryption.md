# PIN Encryption with CMS

Use this guide to encrypt PIN values for API parameters such as `PayerPINENC`, `MERCHPINENC` and `BILLERPINENC`. Send the complete CMS EnvelopedData message as one Base64 string in the parameter named by the endpoint documentation.

## Production service

| Setting | Value |
|---------|-------|
| HTTPS service port | `11003` |
| HTTPS URL | `https://192.168.19.200:11003/` |
| API user | To be provided later |
| API password | To be provided later |

API caller authentication is required in addition to the encrypted PIN. See [Authentication](authentication.md) and [Service Parameters](service_parameters.md).

## Certificate and public key

- [Download the production certificate: timm_api.cer](../certificates/timm_api.cer)
- [Download the extracted public key: timm_api-public-key.pem](../certificates/timm_api-public-key.pem)

`timm_api.cer` is a PEM-encoded X.509 certificate containing a public key. Use it as the CMS recipient certificate. The separate `BEGIN PUBLIC KEY` file contains only the public key and cannot replace an X.509 certificate in tools that require a recipient certificate. No private key is included.

| Certificate field | Value |
|-------------------|-------|
| Subject | `CN=API.ORANGE.COM.LR, OU=MIS, O=ORANGE LIBERIA, L=MONROVIA, C=LR` |
| Issuer | `CN=API.ORANGE.COM.LR, OU=MIS, O=ORANGE LIBERIA, L=MONROVIA, C=LR` |
| Public key | RSA, 2048 bits |
| Serial number | `1FD4E56554C01A337922E6CE9FDF63909C57176F` |
| Valid from (UTC) | `2022-11-20 23:59:49` |
| Valid until (UTC) | `2122-10-27 23:59:49` |
| X.509 certificate SHA-256 fingerprint | `E3C99B367EF4799698A7DD81A0655586A6B458455F2A05A548379BEC3DBC3FD0` |
| Downloaded .cer file SHA-256 | `D03C1F39FF2F636232DEA7C4FAFDAE1E393828E0061112E9AD318C03B7FFC69E` |

The certificate fingerprint is calculated over the DER certificate. The file checksum is calculated over the supplied PEM file bytes; they identify different representations of the same certificate.

This certificate is for application PIN encryption. HTTPS server-certificate validation is configured separately. For Dev/Test requests, obtain that environment's recipient certificate; its public key is listed in [Service Parameters](service_parameters.md).

## Encryption format

1. Treat the PIN as text and preserve leading zeros. Encrypt only the PIN's bytes, without a byte-order mark, trailing newline or JSON wrapper.
2. Create a CMS EnvelopedData message for the production certificate. The examples below use AES-128-CBC content encryption and RSA key transport, matching the existing TIMM CMS encryption profile.
3. Encode the entire binary CMS message as a single-line Base64 string.
4. Put that string in the endpoint's PINENC parameter. Use the exact parameter name and casing documented for the endpoint.

CMS uses a generated content-encryption key for the PIN and protects that key for the recipient. Sending only an RSA-encrypted PIN, a bare AES ciphertext, a PEM block or an S/MIME message is not the same wire format. See [RFC 5652, section 6](https://www.rfc-editor.org/rfc/rfc5652.html#section-6).

## OpenSSL example

Run from the repository root with OpenSSL installed. `0000` is a synthetic example PIN; replace it locally with the PIN to encrypt.

```bash
printf %s '0000' | \
  openssl cms -encrypt -binary -aes-128-cbc \
    -outform DER -recip certificates/timm_api.cer | \
  openssl base64 -A
```

`printf` supplies no trailing newline. OpenSSL's `-binary` option preserves the input bytes, `-outform DER` produces the binary CMS message, and `base64 -A` produces one Base64 line. These options are documented in [openssl-cms](https://docs.openssl.org/3.0/man1/openssl-cms/) and [openssl-base64](https://docs.openssl.org/3.0/man1/openssl-enc/).

## PowerShell 7 example

Run from the repository root. This example uses .NET CMS support and the same synthetic PIN, with no certificate-store installation required.

```powershell
Add-Type -AssemblyName System.Security.Cryptography.Pkcs

$certificate = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new(
    (Resolve-Path './certificates/timm_api.cer').Path)
$pin = '0000' # Synthetic example; replace locally.
$content = [System.Security.Cryptography.Pkcs.ContentInfo]::new(
    [System.Text.Encoding]::UTF8.GetBytes($pin))
$algorithm = [System.Security.Cryptography.Pkcs.AlgorithmIdentifier]::new(
    [System.Security.Cryptography.Oid]::new('2.16.840.1.101.3.4.1.2')) # AES-128-CBC
$cms = [System.Security.Cryptography.Pkcs.EnvelopedCms]::new($content, $algorithm)
$recipient = [System.Security.Cryptography.Pkcs.CmsRecipient]::new(
    [System.Security.Cryptography.Pkcs.SubjectIdentifierType]::IssuerAndSerialNumber,
    $certificate)
$cms.Encrypt($recipient)
$pinEnc = [System.Convert]::ToBase64String($cms.Encode())
```

`$pinEnc` contains the value to place in the request. .NET's API is documented under [EnvelopedCms](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.pkcs.envelopedcms).

## Request value

For an endpoint that accepts `PayerPINENC`, include the generated value inside `param` along with that endpoint's other required fields:

```json
{
  "auth": {
    "user": "<api-user>",
    "pwd": "<api-password>"
  },
  "param": {
    "PayerPINENC": "<single-line Base64 of the complete CMS message>"
  }
}
```

This is a request fragment, not a complete payment request. Use `MERCHPINENC`, `BILLERPINENC` or another field only where the endpoint documents it. If sending the value in a query string, URL-encode it so Base64 characters such as `+`, `/` and `=` are preserved. Prefer the HTTPS JSON body where the endpoint supports it.

## Validation

The certificate's public key matches the production key supplied with this documentation. The CMS examples are checked locally with synthetic input; local encryption and message inspection do not establish successful decryption by the deployed production service. Confirm the target API accepts the encrypted value in its test workflow before a real transaction.
