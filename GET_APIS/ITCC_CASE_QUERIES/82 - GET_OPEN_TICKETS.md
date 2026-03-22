 # `GET_OPEN_TICKETS`

## Overview

Retrieves open tickets based on specified filter criteria.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_OPEN_TICKETS` |
| Authentication | Basic + API Token |

**Credentials:**
- **User:** (provided in `Authorization: Basic {base64-encoded-credentials}`)
- **Password:** (provided in `Authorization: Basic {base64-encoded-credentials}`)
- **API Token:** `<API Token>` (provided in `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Must be sent via header |
| `authorization` | Authentication username and password | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASETYPE` | Call type name. for example, Incident |
| `ENDUSER` | The username of the end user associated with the ticket |
| `CURRENT_STATUS` | Current status of the ticket |
| `CURRENT_QUEUE` | The group to which the ticket is currently assigned |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684 |
| `FROMUPDATEDATE` | Retrieves all tickets updated after a specific date. Date format: YYYYMMDD |
| `PARTYNAME` | Retrieves all tickets associated with a specific party name |

---

## Example

### Request

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_OPEN_TICKETS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'CASETYPE: Incident' \
--header 'CURRENT_STATUS: Reopened' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```

### API Output

**Success:**
```json
{
    "items": [
        {
```