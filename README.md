# BCRoll Beta 0.12.0

ตัวติดตั้ง Windows และช่องอัปเดตออนไลน์ของ BCRoll โดย JKFASTDEV  
[ดาวน์โหลดตัวติดตั้ง Windows](https://raw.githubusercontent.com/jkfastdevth/bcroll-updates/main/BCRoll-Setup-0.12.0.exe)

รุ่นทดสอบ: อ่านต้นทางอย่างเดียว ตรวจสุขภาพข้อมูลและยอดปิด 7 หมวด สร้างเฉพาะฐานทดสอบที่รองรับ ยังไม่เปิดถ่ายโอนยอดบัญชีจริงเข้า BC Account หรือ SMA

- ติดตั้งต่อผู้ใช้ Windows ไม่ต้องใช้สิทธิ์ผู้ดูแล เก็บโปรไฟล์เดิม
- ตรวจอัปเดตผ่าน HTTPS และตรวจ RSA/SHA-256 ก่อนติดตั้ง ไม่ติดตั้งเองโดยพลการ
- ใช้ Microsoft .NET Framework ที่รองรับ TLS 1.2; การสร้างฐานทดสอบต้องมี SQL Parser 10.0 และ BC Account ที่ติดตั้งและได้รับอนุญาตแล้ว
- ตัวติดตั้งยังไม่ได้รับ Authenticode certificate จาก CA; Windows อาจแสดง unknown publisher
- ที่เก็บนี้มีเฉพาะตัวติดตั้งและไฟล์ตรวจอัปเดต ไม่มี source code, ฐานลูกค้า, ข้อมูลการเชื่อมต่อ, สคริปต์ SQL ของผู้ผลิต หรือคีย์ส่วนตัว