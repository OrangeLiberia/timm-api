# Service Parameters

## Production

| Setting | Value |
|---------|-------|
| Server | `192.168.19.200` |
| HTTPS service port | `11003` |
| HTTPS URL | `https://192.168.19.200:11003/` |
| User | To be provided later |
| Password | To be provided later |
| Certificate for PIN encryption | [timm_api.cer](../certificates/timm_api.cer) |

Use the production certificate to encrypt PINENC parameters as CMS EnvelopedData and send the complete Base64-encoded message. See [PIN encryption with CMS](pin_encryption.md) for certificate details and examples.

### Public key

The following key is extracted from the production certificate. CMS tools that require a recipient certificate should use the downloadable `.cer` file above.

```pem
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA0EPa7AwiUGtI2OUdqlTR
YKdGe4QIIC8xQE1ClyM2ignLYlFExXqyDj1Fkb25gjjg+4IoQI2DkTGhF2r2ACMt
mwtWrOi1ynb3xt4WSPfI1N3Oy87SshXz1WMu/m1gXNfKe0ZJ8KkE2rZABeRQJtVD
bPVsrpdimDK2pIyiTmnTQyK6uXQANMWVmWpSY1KPqpYsK5TLxF43eO7fyC7BZxlO
2mEvpIemIuEXoTD06Jr3lDIRTOmCLY0vnhs5D0/sohLQVnLoB/YxDZuo748d1RRt
8Ygd/kzWuWZmp2OMVRvwgyqGEEmkEIhqsjfWc46HdF3bgTru1SP6sZtz7TePVZZg
qwIDAQAB
-----END PUBLIC KEY-----
```

## Dev/Test

| Setting | Value |
|---------|-------|
| Server | `192.168.19.210` |
| VPN HTTPS URL | `https://192.168.19.210:11003/` |
| Internet HTTPS URL | `https://APIDEV.Orange.com.lr/` |
| User | To be provided later |
| Password | To be provided later |
| Certificate for PIN encryption | `devtest_cert.crt` — obtain the Dev/Test certificate separately |

The production certificate above is for production requests. The existing Dev/Test public key is retained below; the Dev/Test certificate file has not been supplied in this repository.

### Public key

```pem
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAs+O5FpOyUUFuJwAkBKo4
gjzn4rYcg3y+TSphhCeHcWOmD6T6gNP/2QCjDTNUHsl4uLzrO6ADbUTzovghOG2S
3IqCwHu1WHf2CgKxzRwymr++dHY1ximBcT28HVrt5TKo9qNELzcSZKbIXfZvT44I
wQlMnsHo1XXA02w9mYx+q3rOE+V/aOOSvDWiXy66IjeeGFBr5FHdohtnGcTYVN2a
VuH8tnKWaxlatH3OW/T5esaunUkp8Whrby0p4errY5P2izEDt4qjCGNy66UdI3qz
HpksPaFwQ6WJbEftzN7kLUaO7FjD3QFrBqfeQLsT4RrsI8rZ/ZUf4Wt88bfuqLt1
uwIDAQAB
-----END PUBLIC KEY-----
```
