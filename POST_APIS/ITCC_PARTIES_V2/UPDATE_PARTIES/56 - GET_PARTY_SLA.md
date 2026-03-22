 # `UPDATE_OBJECT`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | |

**Credentials:**
- User: 
- Password: 
- API Token: 

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `PARTY_NAME` | PARTY | |
| `TYPE_NAME` | Support | |
| `FROM_DATE` | 01/01/2022 | |
| `TO_DATE` | 01/01/2022 | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| | |

---

## Request Example

```json
{
    "PARTY_NAME" : "PARTY",
    "TYPE_NAME" : "Support" ,
    "FROM_DATE" : "01/01/2022" ,
    "TO_DATE" : "01/01/2022" 
}
```

---

## Response Example

```json
{
"ITCC_STATUS":"OK"
,"ITCC_CONTRACT":"1000008"
}
```

---

## API Output

### Success

The following statuses can be returned:

- 401 UNAUTHORIZED - The user/password or the security key is incorrect.
- 1320 PARTY_NAME Is Mandatory – PARTY_NAME must have a value.
- 1320 Invalid PARTY_NAME - the party does not exist.
- 1330 Invalid TYPE_NAME
- 1340 Invalid SLA_NAME