 # `ADD_CASE_NOTE`

## Overview

Add a note to a case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *(not specified in source)* |
| Authentication | User, Password, API Token |

**Credentials:**
- Username: `<username>`
- Password: `<password>`
- Request Headers: `ITCCSECKEYCASES` `<API Token>`

---

## Parameters

> Body raw (Json)

### Required Parameters

| Parameter | Description |
|-----------|-------------|
| `CASEID` | The case ID to add the note to. |
| `EXTERNAL_CASE` | The external case reference to add the note to. |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| `NOTEBODY` | The body content of the note. |
| `NOTETITLE` | The title/subject of the note. |
| `USERNAME` | The username to associate with the note. |

---

## Request Examples

```json
{
"CASEID":"116761", 
"NOTEBODY":"This is the note body", 
"NOTETITLE":"This is my subject", 
"USERNAME":"API"
}
```

```json
{
"EXTERNAL_CASE":"XNT3985521", 
"NOTEBODY":"This is the note body", 
"NOTETITLE":"This is my subject", 
"USERNAME":"API"
}
```

---

## API Output

### Success

```json
{
"ITCC_STATUS":"OK"
,"ITCC_CASE":"116761"
}
```

### Error Statuses

The following statuses can be returned:

- 401 UNAUTHORIZED - The user/password or the security key is incorrect.
- 1301 INVALID CASEID – Provided CASEID is not found.
- 1302 INVALID USERNAME FOR UPDATES – The provided user is invalid.