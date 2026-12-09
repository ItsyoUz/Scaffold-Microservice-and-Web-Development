# Act 3 — บันทึกผลทดสอบ authentication และ authorization
ชื่อเล่น: ภูมิ  เลขที่: 17

| กรณีตรวจ | ผลที่คาด | ผลที่ตรวจจริง | สถานะ (ผ่าน/ไม่ผ่าน/ยังไม่ได้ตรวจ) |
| --- | --- | --- | --- |
| ไม่มี cookie: products | 401 และ UNAUTHENTICATED | `401 {"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| unknown session: products | 401 และ UNAUTHENTICATED | `401 {"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| buyer: products | 200 และรายการสินค้าตาม contract | `200 {"data":[...]}` | ผ่าน |
| buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | `403 {"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| admin: admin audit | 200 และ data.allowed เป็น true | `200 {"data":{"allowed":true}}` | ผ่าน |
| bun test | 4 tests ผ่าน | 4 pass, 0 fail | ผ่าน |
| bun run check | คำสั่งสำเร็จ | lint, typecheck และ test ผ่าน | ผ่าน |
| curl ไม่มี cookie: products | 401 และ UNAUTHENTICATED | `HTTP/1.1 401` `{"error":{"code":"UNAUTHENTICATED"}}` | ผ่าน |
| curl buyer: products | 200 และรายการสินค้าตาม contract | `HTTP/1.1 200` `{"data":[...]}` | ผ่าน |
| curl buyer: admin audit | 403 และ FORBIDDEN; ไม่มีข้อมูล audit | `HTTP/1.1 403` `{"error":{"code":"FORBIDDEN"}}` | ผ่าน |
| curl admin: admin audit | 200 และ data.allowed เป็น true | `HTTP/1.1 200` `{"data":{"allowed":true}}` | ผ่าน |

บันทึก output จริงของ test/check และ status/body จาก curl:

### bun test

```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development$ bun test test/auth.test.ts
bun test v1.4.5 (a7733435c)

microservices/test/auth.test.ts:
✓ rejects a request without a session [7.98ms]
✓ rejects an unknown session [0.30ms]
✓ allows buyer products but denies admin audit [0.63ms]
✓ allows the seeded admin session to access admin audit [0.13ms]

 4 pass
 0 fail
 10 expect() calls
Ran 4 tests across 1 file. [589.00ms]
```
```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development/microservices$ bun run check
$ bun run lint && bun run typecheck && bun run test
$ eslint .
$ tsc --noEmit
$ bun test
bun test v1.4.5 (a7733435c)

test/auth.test.ts:
✓ rejects a request without a session [7.57ms]
✓ rejects an unknown session [0.30ms]
✓ allows buyer products but denies admin audit [0.41ms]
✓ allows the seeded admin session to access admin audit [0.11ms]

test/catalog.test.ts:
✓ คืน fixture ทั้งหมดเมื่อไม่ส่ง available [9.44ms]
✓ กรอง available=true [0.39ms]
✓ กรอง available=false [0.12ms]
✓ ปฏิเสธ available=yes ด้วย error body ตามข้อเสนอ [0.25ms]
✓ ปฏิเสธ available= ด้วย status และ body เดียวกัน [0.15ms]

test/health.test.ts:
✓ health route > returns the validated health response [0.44ms]

test/week2-product.test.ts:
✓ quantity 1 [0.06ms]
✓ quantity 2 [0.02ms]
✓ quantity 5 [0.01ms]
✓ zero quantity [0.02ms]
✓ quantity above five [0.06ms]
✓ fractional quantity [0.02ms]
✓ unavailable product [0.04ms]
✓ product remains unchanged [0.03ms]
✓ unavailable pen product [0.02ms]

src/db/schema.test.ts:
✓ ข้อมูลถูกต้องบันทึกสำเร็จและ isActive เริ่มต้นเป็น true [17.45ms]
✓ code ซ้ำถูกปฏิเสธด้วย UNIQUE [6.86ms]
✓ name เป็น NULL ถูกปฏิเสธด้วย NOT NULL [7.39ms]
✓ id เป็น NULL ถูกปฏิเสธด้วย NOT NULL [8.30ms]

 23 pass
 0 fail
 37 expect() calls
Ran 23 tests across 5 files. [661.00ms]
```

### curl

```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development/microservices$ curl -i http://localhost:3000/api/v1/week7/demo/products
HTTP/1.1 401 Unauthorized
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 22:40:27 GMT
Content-Length: 36

{"error":{"code":"UNAUTHENTICATED"}}
```

```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development/microservices$ curl -i -H 'Cookie: demo_session=week7-test-buyer' http://localhost:3000/api/v1/week7/demo/productspi/v1/week7/demo/products
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 22:59:50 GMT
Content-Length: 135

{"data":[{"id":"res-201","code":"ADP-USB-C-01","name":"USB-C Adapter"},{"id":"res-202","code":"KBD-WL-02","name":"Wireless Keyboard"}]}
```

```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development/microservices$ curl -i -H 'Cookie: demo_session=week7-test-buyer' http://localhost:3000/api/v1/week7/demo/admin/audit
HTTP/1.1 403 Forbidden
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 23:01:46 GMT
Content-Length: 30

{"error":{"code":"FORBIDDEN"}}
```

```bash
administrator@PMG-20250103RFG:/mnt/c/Users/Administrator/Pictures/week7/Scaffold-Microservice-and-Web-Development/microservices$ curl -i -H 'Cookie: demo_session=week7-test-admin' http://localhost:3000/api/v1/week7/demo/admin/audit/api/v1/week7/demo/admin/audit
HTTP/1.1 200 OK
Content-Type: application/json;charset=utf-8
Date: Wed, 09 Dec 2026 23:02:01 GMT
Content-Length: 25

{"data":{"allowed":true}}
```
# คำอธิบายรายบุคคล
```
การที่มันส่ง 401 ตอนเเรกเพราะว่ามันไม่รู่จักสิ่งที่เราส่งไปตอนเเรกก็คือ cookie หรือ session ที่มันไม่รู้จักเลยได้ 401 เเต่พอส่ง demo_session=week7-test-buyer ไปมันก็จะไปหาในนั้นเเล้วใน demo_session มันก็จะไปเจอ buyer ทำให้รู้เเล้วเเละไม่คืน 401 
ส่วนของ api/v1/week7/demo/admin/auditmin/audit จะจำกัดให้เฉพาะ admin เท่านั้นเพราะงั้นตอนที่ run curl test-buyer เลยได้ 403 เพราะว่ามันบังคับให้เป็น admin เท่านั้นถึงจะมีสิทธิ์
api/v1/week7/demo/products/products อันนี้จะไม่จำกัดสิทธ์ เข้าได้ทั้ง admin , buyer เลยได้ 200
ในการทดสอบได้ใช้ทั้ง bun test ตรวจสอบการทำงานของระบบ และ bun run check ตรวจสอบความถูกต้องของโค้ด นอกจากนี้ยังใช้ curl ทดสอบ API กับเซิร์ฟเวอร์ที่เปิดใช้งานจริง เพื่อยืนยันว่า Status Code และข้อมูลที่ตอบกลับตรงตามเงื่อนไขที่กำหนดไว้ 
```