 # `GET_CASE_ATTACHMENTS`

## Overview

Use this API to get the files attached to tickets.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | Get |
| Base URI | `https://app_url/ords/schema_name/ITCC_CASE_QUERIES/GET_CASE_ATTACHMENTS` |
| Authentication | Basic Authentication |

- User: ITCC application user
- Password: ITCC user's password
- API Token: ITCCSECKEYCASES (Security Key provided by ITCC)

---

## Parameters

> All parameter data types are strings.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | header |
| `authorization` | Authentication username and password | |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684 | |

---

## Example

```bash
curl --location \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_ATTACHMENTS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'CASEID: 115684' \
--header 'Authorization: Basic {base64-encoded-credentials}'
```