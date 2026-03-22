 # `UPDATE_OBJECT`

## Overview

Update an existing ticket/case in the system.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | `https://api.example.com/v1/updateObject` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** `API_USER`
- **Password:** `API_PASSWORD`
- **API Token:** `API_TOKEN`

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The unique identifier of the case to update | Body/Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CUSTOM_ATTR_18` | According to the case type setup – additional attributes |
| `CUSTOM_ATTR_19` | According to the case type setup – additional attributes |
| `CUSTOM_ATTR_20` | According to the case type setup – additional attributes |
| `PLAN_START_DATE` | The ticket start date<br>(Date format MM-DD-YYYY) |
| `PLAN_END_DATE` | The ticket end date<br>(Date format MM-DD-YYYY) |
| `STATUS` | The ticket status |
| `QUEUE_NAME` | The ticket assigned group |
| `IMPACT` | The ticket impact |
| `URGENCY` | The ticket urgency |
| `PRIORITY` | The ticket priority |
| `CAB` | Related CAB number, for example: CAB240730361 |
| `RISK_IMPACT_NUMBER` | The risk matrix impact number (for Changes, send as a string) |
| `RISK_PROBABILITY_NUMBER` | The risk matrix probability number (for Changes, send as a string) |
| `SUBMITTER` | User reported the ticket (User Name) |
| `EXTERNAL_CASE` | Reference to an external ticket number |
| `ATTACHMENT_LINK` | A file URL to be attached to the ticket. When provided, the system downloads the file from the given link and attaches it |