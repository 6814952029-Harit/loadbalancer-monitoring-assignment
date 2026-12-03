# รายงานแบบฝึกหัด Load Balancer & Server Monitoring (Assignment 1 & 2)

---

**ข้อมูลผู้จัดทำ**
- **ชื่อ-นามสกุล:** นาย หฤษฎ์ ศรีเดือน
- **รหัสนักศึกษา:** 6814952029
- **กลุ่ม/เซคชั่น:** กลุ่ม 2

---

## 🛠️ แบบฝึกหัดที่ 1: ระบบ Load Balancer ด้วย Docker Compose และ HAProxy

**คำอธิบายการทำงาน**
ระบบนี้ประยุกต์ใช้ HAProxy ทำหน้าที่เป็น Load Balancer กระจายคำขอ (Requests) แบบ Round Robin ไปยัง Backend Server (Flask) จำนวน 2 เครื่อง (`Server 1` และ `Server 2`) ที่รันอยู่บน Docker Container

---

## 🛠️ แบบฝึกหัดที่ 2: ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Monitoring System)

**คำอธิบายการทำงาน**
ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อ (Online/Offline) ของเซิร์ฟเวอร์เป้าหมายที่กำหนดไว้ในไฟล์ `config/servers.json` แบบ Real-time โดยแบ่งการทำงานออกเป็นส่วน Frontend (Flask Web Interface) และ Backend (Monitoring Service)

### วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
```bash
docker-compose up -d