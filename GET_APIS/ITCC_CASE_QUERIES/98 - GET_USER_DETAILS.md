 # `GET_USER_DETAILS`

## Overview

Use this API to get users' information by phone number.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | GET |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_USER_DETAILS` |
| Authentication | Basic Authentication |

**Credentials:**
- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All parameters data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | header |
| `authorization` | Authentication username and password | |
| `USER_PHONE_NUMBER` | Call type name. for example, Incident<br><br>The request must include at least one parameter. | |

---

## Example

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_USER_DETAILS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'USER_PHONE_NUMBER: 1234567890' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```