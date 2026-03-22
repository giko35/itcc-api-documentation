 # `GET_ASSETS`

## Overview

---

## Endpoint Details

| Property | Value |
|----------|-------|
| Method | `GET` |
| Base URI | `https://xxxx/ords/schema/ITCC_ASSETS/GET_ASSETS` |
| Authentication | Basic + API Token |

**Credentials:**
- **User:** (base64-encoded in `Authorization` header)
- **Password:** (base64-encoded in `Authorization` header)
- **API Token:** `<API Token>` (passed in `ITCCSECKEYCASES` header)

---

## Parameters

> All parameters can be submitted in the request body or as headers.

### Required Parameters

| Parameter | Description | Location |
|-----------|-------------|----------|
| `EQUIPMENT_CODE` | Equipment code to identify the asset | Header |

### Optional Parameters

| Parameter | Description |
|-----------|-------------|
| — | — |

---

## Example Request

```bash
curl --location --request GET \
'https://xxxx/ords/schema/ITCC_ASSETS/GET_ASSETS' \
--header 'ITCCSECKEYCASES: <API Token>' \
--header 'EQUIPMENT_CODE: PC003114897' \
--header 'Authorization: Basic {base64-encoded-credentials}' \
--data-raw ''
```

---

## Example Response

```json
{
    "items": [
        {
            "display_name": "as34dfgwr455",
            "equipment_code": "PC003114897",
            "party_country": null,
            "party_city": null,
            "category": "IPAD",
            "disable_date": null,
            "last_update_date": "2024-06-24T05:23:30Z",
            "status_name": "Active",
            "user_expired": null,
            "org_code": null,
            "type_id": 263,
            "icon_type_file_name": "lAPTOP.png",
            "party_site_id": null,
            "user_status": "Active",
            "loan_start_date": null,
            "loan_end_date": null,
            "tiam_equipment_id": 21500,
            "tiam_equipment_id2": 21500,
            "eq_with_owner": "PC003114897 (as34dfgwr455) - User2 End",
            "owner_name": "User2 End",
            "equipment_type": "Workstation",
            "owner_user_name": "END_USER2",
            "owner_user_email": "xxx@hotmail.com",
            "owner_user_att1": null,
            "owner_user_att2": "Finance",
            "owner_user_att3": "27-JUN-2024",
            "owner_user_att4": "27-JUN-2024",
            "owner_user_att5": "27-JUN-2024",
            "owner_user_location_1": null,
            "owner_user_location_2": null,
            "owner_user_location_3": null,
            "owner_user_location_4": null,
            "asset_location_1": "xxx"
        }
    ]
}
```

---

## API Output

**Success:**