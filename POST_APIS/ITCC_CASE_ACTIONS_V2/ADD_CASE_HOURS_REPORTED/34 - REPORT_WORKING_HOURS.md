 # `UPDATE_OBJECT`

## Overview

Update working hours for a case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | (not specified in source) |
| Authentication | Basic Auth |

**Credentials:**
- **Username:** `<username>`
- **Password:** `<password>`
- **API Token:** `ITCCSECKEYCASES` — `<API Token>` (must be sent via header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC<br>Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |
| `CASEID` | The case ID - identifier | Body |
| `USERNAME` | The user reporting the working hours (ITCC username - uppercase) | Body |
| `HOURS_REPORTED` | The number of the working hours | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `DATE_OF_REPORT` | The date of the work hours, if empty, defaults to today.<br>Date format: DD-MON-YYYY (example: 09-AUG-2025) |
| `FROM_HOUR` | Start time of working hours reporting, for example, 09:00 |
| `TO_HOUR` | Etime of working hours reporting, for example, 12:00 |
| `ACTIVITY` | The activity done |
| `COMMENTS` | Additional information about the working hour reporting |

---

## Example Request

**Authorization:** Basic Auth

**Request Headers:**
```
ITCCSECKEYCASES: <API Token>
```

**Body raw (Json):**
```json
{
    "CASEID": "119313"
}
```