 # `CREATE_CASE`

## Overview

Create a new case in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | `https://api.itcc.com/v1/cases` |
| Authentication | Basic Auth + API Token |

**Credentials:**
- **User:** Your ITCC username
- **Password:** Your ITCC password
- **API Token:** `ITCCSECKE` (Security Key provided by ITCC, must be sent via header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKE` | Security Key provided by ITCC. Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |
| `CASETYPE` | Call type name, e.g., Incident | Body |
| `USERNAME` | The end user's username (default to ITCC user if not provided) | Body |
| `CASESUBJECT` | The case subject (Title) | Body |

**Note:** Either `CATEGORY` or `CATEGORYID` must be provided (one is required).

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CATEGORY` | 3 category segments concatenated and separated by ' - '. For example: CATNAME_1\|\|' - '\|\|CATNAME_2\|\|' - '\|\|CATNAME_3 | Body |
| `CATEGORYID` | The CATEGORY ID can be passed instead of the category concatenated string | Body |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASE_SOURCE` | Case Source – "API" |
| `CASE_PROBLEM_DESC` | Case Description |
| `PARENT_CASE_ID` | Parent Case ID |
| `CUSTOM_ATR_1` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_2` | According to the case type setup – additional attributes |
| `CUSTOM_ATR_3` | According to the case type setup – additional attributes |