 # `GET_FILE_CONTENT`

## Overview

Use this API to get the file's content attached to tickets.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_FILE_CONTENT` |
| Authentication | Basic Authentication |

**Credentials:**
- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All parameter data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | |
| `FILE_ID` | The unique file ID of the attachemen | |

---

## Example

```bash
curl --location \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_ATTACHMENTS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'FILE_ID: 48534532' \
--header 'Authorization: Basic {base64-encoded-credentials}'
```

---

## Failed Responses

### Authentication Error: