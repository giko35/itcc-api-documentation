 # `ITCC_STATUS`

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
- API Token: `ITCCSECKEYCASES <API Token>`

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `ITCC_STATUS` | | |
| `ITCC_CASE` | | |
| `itcc_case` | | |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `ADD_MAIL` | Add additional recipients (CC) to the ticket. For multiple email addresses, separate them with a colon (:) |

---

## Request Body

### Incident

```json
{
    "CASETYPE" : "Incident" ,    
    "CATEGORY" : "Hardware - Printer - Toner",
    "CASESUBJECT" : "problem with report, postman" ,
    "USERNAME" : "SUE" ,
    "URGENCY" : "Medium" ,
    "IMPACT" : "Low-Single User"
}
```

### Normal Change

---

## API Output

### Success:

```json
{ 
"ITCC_STATUS":"OK" ,"ITCC_CASE":"393072" ,"itcc_case":"393072"
}
```

The following statuses can be returned: