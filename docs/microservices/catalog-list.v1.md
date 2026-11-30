# API รายการสินค้า

- **สถานะ:** PROPOSED
- **รุ่น:** v1
- **เจ้าของข้อเสนอ:** Microservice

## คำขอ

```http
GET /api/v1/catalog/products
```

| หัวข้อ | รายละเอียด |
|---|---|
| Request body | ไม่ส่ง |
| Query | `available` (เลือกใส่ได้) รับค่า `true` หรือ `false` |

## ข้อมูลสินค้า

| id | ชื่อสินค้า | priceSatang | available |
|---|---|---:|---|
| pencil | ดินสอ | 1200 | true |
| ruler | ไม้บรรทัด | 2000 | false |
| eraser | ยางลบ | 800 | true |
| sharpener | กบเหลาดินสอ | 1500 | false |

## กรณีการใช้ Query

| Query | Status | Response Body | เหตุผล |
|---|---|---|---|
| ไม่ใส่ `available` | 200 | `data` แสดงสินค้าทั้งหมด | ไม่ได้ระบุว่าต้องการ `true` หรือ `false` จึงแสดงสินค้าทุกรายการ |
| `available=true` | 200 | `data` มีดินสอและยางลบ (2 รายการ) | ดินสอและยางลบมี `available = true` |
| `available=false` | 200 | `data` มีไม้บรรทัดและกบเหลาดินสอ (2 รายการ) | ไม้บรรทัดและกบเหลาดินสอมี `available = false` |
| `available=yes` | 422 | error 422 | ค่าไม่ตรงกับที่กำหนด (รับเฉพาะ `true` หรือ `false`) |

## ตัวอย่าง

**คำขอ:**

```http
GET /api/v1/catalog/products
```

**Response:**

```json
{
  "data": [
    { "id": "pencil", "name": "ดินสอ", "priceSatang": 1200, "available": true },
    { "id": "ruler", "name": "ไม้บรรทัด", "priceSatang": 2000, "available": false }
  ]
}
```
