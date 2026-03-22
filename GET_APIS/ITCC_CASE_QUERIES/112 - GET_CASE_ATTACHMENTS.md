 # `GET_CASE_ATTACHMENTS`

## Overview

This API retrieves attachments associated with a specific case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CASE_ATTACHMENTS` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** (as provided)
- **Password:** (as provided)
- **API Token:** (as provided)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier for the case | URI |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| — | — |

---

## API Output

### Success Response

```json
{
  "items": [
    {
      "file_name": "Relate Asset Widget.pdf",
      "case_id": 199616,
      "file_id": 37394,
      "file_creation_date": "2025-10-28T12:50:12Z",
      "file_type": "application/pdf"
    },
    {
      "file_name": "how_to_setup_categories.pdf",
      "case_id": 199616,
      "file_id": 37393,
      "file_creation_date": "2025-10-28T12:50:11Z",
      "file_type": "application/pdf"
    }
  ],
  "first": {
    "$ref": ""
  }
}
```

### Failed Responses

**Authentication Error:**
```json
{
  "items": [
    {
      "user_name": "Authentication Error"
    }
  ]
}
```

**Missing Required Parameter:**
```json
{
  "items": [
    {
      "type_name": "CASEID Is Mandatory"
    }
  ]
}
```

---

## Error Conditions

| Condition | Error |
|-----------|-------|
| Authentication failure | `Authentication Error` |
| `CASEID` not included in the URI | `CASEID Is Mandatory` |