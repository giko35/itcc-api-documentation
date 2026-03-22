 # `CONTRACT_UPDATE`

## Overview

Update an existing contract in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *Not specified in source* |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **API Token:** `ITCCSECKEYCASES` — `<API Token>` (must be sent via header)

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC | Header |
| `authorization` | Authentication username and password | — |
| `CONTRACT_NAME` | The contract name | — |
| `PARTY_NAME` | The party name | — |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `FROM_DATE` | Contract start date DD/MM/YYYY |
| `TO_DATE` | Contract end date DD/MM/YYYY |
| `STATUS` | According to the contract status codes setup:<br>• Active<br>• New<br>• For Renewal<br>• Cancel |
| `SLA_NAME` | The SLA template name, according to the SLA setup (SLA template names) |
| `TYPE_NAME` | According to the contract type setup:<br>• IPS monitoring<br>• SOC<br>• Support |
| `CUSTOMER_PO_NUMBER` | Customer PO number |
| `QUOTE_NUMBER` | Quote Number |

---

## Example

**Authorization:** Basic Auth

```
Username: <username>
Password: <password>
```

**Request Headers:**

```
ITCCSECKEYCASES: <API Token>
```

**Body raw (Json):**

```json
{
  "CONTRACT_NAME": "",
  "PARTY_NAME": "",
  "FROM_DATE": "",
  "TO_DATE": "",
  "STATUS": "",
  "SLA_NAME": "",
  "TYPE_NAME": "",
  "CUSTOMER_PO_NUMBER": "",
  "QUOTE_NUMBER": ""
}
```