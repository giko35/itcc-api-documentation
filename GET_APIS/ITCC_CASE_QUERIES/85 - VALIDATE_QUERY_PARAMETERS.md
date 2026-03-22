 # `Error Response`

---

## Overview

The request didn't include at least one query parameter.

---

## Error Details

| Property | Value |
|----------|-------|
| **Error Type** | Validation Error |
| **Error Message** | Error - query include at least 1 parameter |

---

## Required Query Parameters

At least one of the following parameters must be included in the request:

- `ENDUSER`
- `PARTYNAME`
- `CASEID`
- `FROMUPDATEDATE`
- `CREATIONDATE`
- `CURRENT_QUEUE`
- `CASETYPE`
- `CURRENT_STATUS`

---

## Example Error Response

```json
{
    "items": [
        {
            "case_user_id": "Error - query include at least 1 parameter        
(ENDUSER/PARTYNAME/CASEID/FROMUPDATEDATE/CREATIONDATE/CURRENT_QUEUE/CASETYPE/
CURRENT_STATUS",
            "status_flag": null,
            "case_id": null
        }
    ]
}
```