 # `ATTACH_FILE`

## Overview

API for attaching files to a case.

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `POST` |
| Base URI | *(not specified in source)* |
| Authentication | Basic |

**Credentials:**
- User: *(not specified)*
- Password: *(not specified)*
- API Token: *(not specified)*

---

## Parameters

> All parameters can be submitted in the request body or as headers

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `CASEID` | The case ID to attach the file to | Header |
| `FILENAME` | The name of the file being attached | Header |
| `CONTENT_TYPE` | The MIME type of the file (e.g., `application/pdf`) | Header |
| `USERNAME` | The username of the agent attaching the file | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| *(none specified)* | |

---

## Example Request

```bash
curl -X POST \
  -H "authorization: Basic {base64-encoded-credentials}" \
  -H "CASEID: 476532" \
  -H "FILENAME: example.pdf" \
  -H "CONTENT_TYPE: application/pdf" \
  -H "USERNAME: AGENT1" \
  --data-binary "@example.pdf"
```

---

## API Output

### Success Response

```json
{
"ITCC_STATUS":"OK"
,"ITCC_CASE":"119313"
}
```

---

## Response Statuses

The following statuses can be returned:

- **401 UNAUTHORIZED** - The user/password or the security key is incorrect.
- **1319 Invalid CASEID** – Provided CASEID is not found.
- **1319 Invalid USERNAME** – The provided user is invalid.