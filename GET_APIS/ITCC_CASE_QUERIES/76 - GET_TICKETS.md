 # `GET_TICKETS`

## Overview

Retrieves ticket information based on specified criteria.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | POST |
| Base URI | `https://api.itcc.com/v1/get_tickets` |
| Authentication | Basic Auth |

**Credentials:**
- **User:** Your API username
- **Password:** Your API password
- **API Token:** `ITCCSECKEYCASES` (Security Key provided by ITCC, must be sent via header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCCSECKEYCASES` | Security Key provided by ITCC. Must be sent via header | Header |
| `authorization` | Authentication username and password | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `CASETYPE` | Call type name. for example, Incident. The request must include at least one parameter. |
| `ENDUSER` | The username of the end user associated with the ticket. The request must include at least one parameter. |
| `CURRENT_STATUS` | Current status of the ticket. The request must include at least one parameter. |
| `CURRENT_QUEUE` | The group to which the ticket is currently assigned. The request must include at least one parameter. |
| `CASEID` | The unique case ID (without prefix) of the ticket, for example, 115684. The request must include at least one parameter. |
| `FROMUPDATEDATE` | Retrieves all tickets updated after a specific date. Date format: YYYYMMDD. The request must include at least one parameter. |
| `FROMUPDATEDATETIME` | Retrieves all tickets updated after a specific date and time. Date format: YYYYMMDD HH24:MI. The request must include at least one parameter. |
| `CREATIONDATE` | Retrieves all tickets created after a specific date. Date format: YYYYMMDD. The request must include at least one parameter. |
| `CREATIONDATETIME` | Retrieves all tickets created after a specific date and time. Date format: YYYYMMDD HH24:MI. The request must include at least one parameter. |
| `TOCREATIONDATE` | Retrieves all tickets created before a specific date. The request must include at least one parameter. |