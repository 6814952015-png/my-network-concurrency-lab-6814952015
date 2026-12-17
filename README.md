# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา:  Network Programming
เสนอ: อาจารย์ วสุพล เผือกนําผล
จัดทำโดย: นายศรัณยพงศ์  ทองอินทร์ รหัสนักศึกษา  6814952015

---

## 📌 สรุปแบบฝึกหัด
Repository นี้ประกอบด้วย 2 ส่วนหลัก:
1. **Multithreading** - ดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - ใช้ `asyncio` และ `aiohttp` ดึงข้อมูลแบบ Non-blocking I/O

---

## 📁 โครงสร้างโปรเจกต์
- 📂 [Multithreading](./Multithreading) : ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- 📂 [Asynchronous](./Asynchronous) : ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีรันโปรแกรม

ติดตั้งไลบรารี:
```bash
pip install requests aiohttp
```

รัน:
```bash
python Multithreading/Multithreading.py

python Asynchronous/Asynchronous.py
```

---

## 📸 ผลลัพธ์

### แบบฝึกหัดที่ 1: Multithreading
![Multithreading Result](Multithreading/images/result_mt.png)
<img width="913" height="198" alt="1" src="https://github.com/user-attachments/assets/44aedaff-f54c-4d2c-b2f3-f0770b551745" />


### แบบฝึกหัดที่ 2: Asynchronous
![Asynchronous Result](Asynchronous/images/result_async.png)
<img width="796" height="180" alt="1" src="https://github.com/user-attachments/assets/060b9ddf-0f96-44f6-8947-fc41d85de216" />

---

## 📝 สรุปผลการทดลอง
- **Multithreading**: `Starting download` ขึ้นครบทุก URL ก่อน `Finished` ตัวแรก แสดงว่าทุก thread เริ่มพร้อมกัน และ `thread.join()` ทำให้ `All downloads completed.` ขึ้นเป็นบรรทัดสุดท้าย
- **Asynchronous**: ใช้ thread เดียว สลับงานตอนรอ I/O ด้วย `await` และรวมงานด้วย `asyncio.gather()`
- Status Code 403 และ 429 เป็นการตอบกลับของเซิร์ฟเวอร์ปลายทาง ไม่ใช่ข้อผิดพลาดของโค้ด
