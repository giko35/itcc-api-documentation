 # `GET_CATEGORIES`

## Overview

API Output

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | |
| Base URI | |
| Authentication | |

**Credentials:**
- **User:** 
- **Password:** 
- **API Token:** 

---

## Parameters

> 

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|

### Optional Parameters

| Parameter | Description |
|-----------|-------------|

---

## Response

### Success

```json
{
  "items": [
    {
      "category_id": "3521",
      "catname_1": "Facilities",
      "catname_2": "Electricity",
      "catname_3": "Off",
      "disable_date": null,
      "default_group_id": 1269,
      "default_assignee_id": null,
      "default_group": "Facilitiies",
      "default_assinee": " ",
      "parent_grouping": null  
    }
  ],
  "first": {
    "$ref": "https://xxxx/ords/schema/ITCC_CASE_QUERIES/GET_CATEGORIES"
  }
}
```

### Failed Responses

#### Authentication Error

```json
{
  "items": [
    {
      "user_name": "Authentication Error",....
    }
  ]
}
```