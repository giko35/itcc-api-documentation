 # `UPDATE_CONTRACT`

## Overview
Update contract details.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | `/api/contract/update` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** Your API username
- **Password:** Your API password
- **API Token:** Your security key

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `CONTRACT_NUMBER` | Contract number to update |
| `TYPE_NAME` | Contract type name |
| `STATUS` | New status for the contract |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `ITCC_STATUS` | ITCC integration status |

---

## Request Example

```json
{
    "CONTRACT_NUMBER": "1000008",
    "TYPE_NAME": "SOC",
    "STATUS": "For Renewal"
}
```

```json
{
    "ITCC_STATUS": "OK"
}
```

---

## API Output

### Success

The following statuses can be returned:

- 401 UNAUTHORIZED - The user/password or the security key is incorrect.
- 1300 CONTRACT_NUMBER MOST NOT BE NULL – CONTRACT_NUMBER must have a value.
- 1310 INVALID CONTRACT NUMBER - the contract number does not exist.
- 1320 Invalid SLA_NAME
- 1330 Invalid TYPE_NAME