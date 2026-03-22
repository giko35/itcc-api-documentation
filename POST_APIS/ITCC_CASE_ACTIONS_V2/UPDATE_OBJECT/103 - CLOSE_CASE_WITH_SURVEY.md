 # `UPDATE_OBJECT`

## Overview

Update an existing case object with survey data and case details.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *Not specified in source* |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **User:** *Not specified*
- **Password:** *Not specified*
- **API Token:** `<API Token>` (passed via `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `END_USER` | The end user associated with the case | Header |
| `CASE_TYPE` | The type of case (e.g., "Incident") | Header |
| `CLOSE_DATE` | The date the case was closed (format: YYYYMMDD) | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `Authorization` | Basic authentication header with base64-encoded credentials |
| `ITCCSECKEYCASES` | API Token for case access |

---

## Request Body

```json
{
  "items": [
    {
      "q1": "Knowledge And Professionalism",
      "q1_score": 4,
      "q2": "Fast Response",
      "q2_score": 3,
      "q3": "Overall Support Experience",
      "q3_score": 3,
      "q4": "Total Satisfacion",
      "q4_score": 3,
      "q5": null,
      "q5_score": null,
      "q6": null,
      "q6_score": null,
      "q7": null,
      "q7_score": null,
      "q8": null,
      "q8_score": null,
      "q9": null,
      "q9_score": null,
      "q10": null,
      "q10_score": null,
      "comments": "great job!",
      "q1_comments": null,
      "survey_name": "Default Survey",
      "case_user_id": "SR0118172",
      "case_id": 118172,
      "title": "Access To Network Folder",
      "end_user": "Allen Sue",
      "days_open": 99.9,
      "severity": "Low",
      "full_category": "Catalog-Permissions-Network Folder",
      "parent_category": "Catalog",
      "category": "Permissions",
      "sub_category": "Network Folder"
    }
  ]
}
```

---

## API Output

### Success

*No additional success response details provided in source.*