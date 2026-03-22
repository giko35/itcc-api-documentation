 # `GET_SUB_TASKS`

## Overview

Retrieves sub-tasks associated with a parent case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SUB_TASKS` |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **User:** (provided in `Authorization` header as base64-encoded credentials)
- **Password:** (provided in `Authorization` header as base64-encoded credentials)
- **API Token:** `<API Token>` (provided in `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASETYPE` | Call type name. for example, Incident<br><br>The request must include at least one parameter. |
| `ENDUSER` | The username of the end user associated with the ticket<br><br>The request must include at least one parameter. |
| `CURRENT_STATUS` | Current status of the ticket<br><br>The request must include at least one parameter. |
| `CURRENT_QUEUE` | The group to which the ticket is currently assigned<br><br>The request must include at least one parameter. |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684<br><br>The request must include at least one parameter. |
| `PARENT_CASE_ID` | The unique parent case ID (without prefix) of the ticket, for example, 115684<br><br>The request must include at least one parameter. |
| `FROMUPDATEDATE` | Retrieves all tickets updated after a specific date.<br><br>Date format: YYYYMMDD<br><br>The request must include at least one parameter. |
| `PARTYNAME` | Retrieves all tickets associated with a specific party name<br><br>The request must include at least one parameter. |

---

## Example Request

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_SUB_TASKS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'PARENT_CASE_ID: 116607' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```