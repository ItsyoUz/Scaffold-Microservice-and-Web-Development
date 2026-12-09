# Week 7 Authentication Plan

Status: PROPOSED — local teaching fixture only

| Endpoint | Cookie / session | ผู้ใช้ / role | Status ที่คาด | Response body ที่คาด | ข้อมูลที่ห้ามคืน | เหตุผล |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /api/v1/week7/demo/products` | ไม่มี cookie | ไม่มี | 401 | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า | ไม่มี cookie จึงยืนยันตัวตนไม่ได้ |
| `GET /api/v1/week7/demo/products` | unknown-session | ไม่มี | 401 | `{"error":{"code":"UNAUTHENTICATED"}}` | รายการสินค้า | session ไม่มีในระบบ จึงยืนยันตัวตนไม่ได้ |
| `GET /api/v1/week7/demo/products` | buyer-session | buyer-01 / buyer | 200 | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit | ล็อกอินแล้ว ดูสินค้าได้ทุก role |
| `GET /api/v1/week7/demo/products` | admin-session | admin-01 / admin | 200 | `{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}` | ข้อมูล admin audit | ล็อกอินแล้ว ดูสินค้าได้ทุก role |
| `GET /api/v1/week7/demo/admin/audit` | ไม่มี cookie | ไม่มี | 401 | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit | ไม่มี cookie จึงยืนยันตัวตนไม่ได้ |
| `GET /api/v1/week7/demo/admin/audit` | unknown-session | ไม่มี | 401 | `{"error":{"code":"UNAUTHENTICATED"}}` | ข้อมูล admin audit | session ไม่มีในระบบ จึงยืนยันตัวตนไม่ได้ |
| `GET /api/v1/week7/demo/admin/audit` | buyer-session | buyer-01 / buyer | 403 | `{"error":{"code":"FORBIDDEN"}}` | ข้อมูล admin audit | ยืนยันตัวตนแล้วแต่ไม่ใช่ admin จึงไม่มีสิทธิ์ |
| `GET /api/v1/week7/demo/admin/audit` | admin-session | admin-01 / admin | 200 | `{"data":{"allowed":true}}` | ข้อมูลอื่นนอกจาก allowed | เป็น admin จึงมีสิทธิ์เข้า audit |