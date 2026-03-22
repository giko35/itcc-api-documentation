 # `CONTRACT_UPDATE`

## Overview

Update an existing contract in the ITCC system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | Not specified in source |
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
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |
| `CONTRACT_NUMBER` | The contract number within the ITCC - identifier | |
| `CONTRACT_NAME` | The contract name | |
| `PARTY_NAME` | The party name | |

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

| | |
|:---|:---|
| Username | `<username>` |
| Password | `<password>` |

**Request Headers:**

| Header | Value |
|--------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

**Body:** raw (Json)