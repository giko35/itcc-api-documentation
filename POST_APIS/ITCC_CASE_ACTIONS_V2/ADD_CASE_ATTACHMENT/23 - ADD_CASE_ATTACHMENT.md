 # `UPDATE_OBJECT`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | Basic Auth |

**Credentials:**
- Username: `<username>`
- Password: `<password>`

---

## Request Headers

| Header | Value |
|--------|-------|
| `ITCCSECKEYCASES` | `<API Token>` |

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `CASEID` | |
| `FILE_NAME` | |
| `CONTENT_TYPE` | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|

---

## Request Body

Format: `raw (Json)`

```json
{
"CASEID" : "113273",
"FILE_NAME" : "NewRelease.pdf",
"CONTENT_TYPE" : "application/pdf"
}
```

---

## API Output

### Success

```json
{ 
"ITCC_STATUS":"OK" 
}
```

### Error Statuses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1319 INVALID CASEID** – The ticket provided was not found.