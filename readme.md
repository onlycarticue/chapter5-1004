# แบบฝึกหัด: การประมวลผลพร้อมกันในโปรแกรมเครือข่าย (Concurrent Network Programming)

รายวิชา: [Network Programming]
เสนอ: [อ.เอ๊ะ]
จัดทำโดย: [ณรงค์ฤทธิ์ เมธาวรากุล] [6814951004]

---

## 📌 สรุปแบบฝึกหัด
Repository นี้จัดทำขึ้นเพื่อส่งแบบฝึกหัดเรื่อง Concurrency ในเครือข่ายคอมพิวเตอร์ ประกอบไปด้วย 2 ส่วนหลักคือ:
1. **Multithreading** - การดาวน์โหลดข้อมูลพร้อมกันด้วยการแบ่ง Thread
2. **Asynchronous Programming** - การใช้ `asyncio` และ `aiohttp` เพื่อดึงข้อมูลแบบไม่บล็อกการทำงาน (Non-blocking I/O)

---

## 📁 โครงสร้างโปรเจกต์
- [📂 Multithreading](./Multithreading) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 1
- [📂 Asynchronous](./Asynchronous) : บรรจุไฟล์ซอร์สโค้ดและรูปภาพของแบบฝึกหัดที่ 2

---

## ⚙️ วิธีการทดสอบและรันโปรแกรม

### 1. สร้างและเปิดใช้งาน Virtual Environment (Windows PowerShell)
รันที่โฟลเดอร์หลักของโปรเจกต์
```powershell
py -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\activate
```

### 2. ติดตั้งไลบรารีที่จำเป็น
```powershell
# สำหรับ Multithreading
pip install requests

# สำหรับ Asynchronous
pip install aiohttp
```

### 3. รันแบบฝึกหัดที่ 1: Multithreading
```powershell
cd Multithreading
python Multithreading.py
cd ..
```

### 4. รันแบบฝึกหัดที่ 2: Asynchronous
```powershell
cd Asynchronous
python Asynchronous.py
cd ..
```

---

## 🖼️ ผลลัพธ์การทำงาน

### แบบฝึกหัดที่ 1: Multithreading
![ผลลัพธ์ Multithreading] <img width="1919" height="1079" alt="Screenshot 2026-12-11 100212" src="https://github.com/user-attachments/assets/5b7fb5bb-cd00-483d-b850-21c191ace49d" />


### แบบฝึกหัดที่ 2: Asynchronous
![ผลลัพธ์ Asynchronous] <img width="1919" height="1079" alt="Screenshot 2026-12-11 100237" src="https://github.com/user-attachments/assets/8a1dc4ae-9aaf-4686-b778-1d6977d9780a" />
<img width="1919" height="1079" alt="Screenshot 2026-12-11 100244" src="https://github.com/user-attachments/assets/c97a4948-ecc0-47ce-bbb3-628f4e69bc50" />
<img width="1919" height="1079" alt="Screenshot 2026-12-11 102604" src="https://github.com/user-attachments/assets/5a3b0f9f-4c15-4113-8309-3cfc64133b3e" />
<img width="1919" height="1079" alt="Screenshot 2026-12-11 102617" src="https://github.com/user-attachments/assets/f5ba72ac-3642-46f5-92f7-320bd1fb5acf" />


