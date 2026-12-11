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
![ผลลัพธ์ Multithreading] 

### แบบฝึกหัดที่ 2: Asynchronous
![ผลลัพธ์ Asynchronous]