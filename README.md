# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายสมชาย รักดี (รหัสนักศึกษา 65xxxxxx)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d

ผลการทดสอบการทำงาน
ภาพแสดงสถานะระบบตอนปกติ (Online)
Server Online
<img width="1919" height="1079" alt="dashboard-online" src="https://github.com/user-attachments/assets/1fd39542-e5be-46c5-82b3-4468ffa63e03" />

ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
Server Offline ```
<img width="1919" height="1079" alt="dashboard-offline" src="https://github.com/user-attachments/assets/89058314-516d-4664-8cc5-a90754298623" />
