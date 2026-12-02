# DOMENOIR (ระบบขายหน้าร้านคาเฟ่)

เว็บแอปพลิเคชันระบบขายหน้าร้าน (Point of Sale) สำหรับร้านกาแฟและคาเฟ่ พัฒนาด้วย **Node.js**, **Express** และ **MongoDB** รองรับการจัดการเมนูเครื่องดื่ม ระบบสมาชิก ระบบยืนยันตัวตนและการกำหนดสิทธิ์ผู้ดูแลระบบ (Admin)

---

## ฟีเจอร์หลักของระบบ (Features)

- **ระบบขายหน้าร้าน (POS & Sales):** บันทึกรายการสั่งซื้อและจัดการข้อมูลการขายหน้าร้าน (`salesController.js`)
- **จัดการเมนูและสินค้า (Product Management):** เพิ่ม ลบ แก้ไขรายการเครื่องดื่มและสินค้าในร้าน (`productController.js`)
- **ระบบลูกค้าและสมาชิก (Customer & Member Management):** จัดเก็บข้อมูลลูกค้าทั่วไป (`customerController.js`) และระบบจัดการสมาชิกของร้าน (`memberController.js`)
- **ระบบยืนยันตัวตนและสิทธิ์ผู้ดูแล (Authentication & Admin):** ระบบล็อกอิน สมัครสมาชิก (`authController.js`) พร้อม Middleware ตรวจสอบสิทธิ์ผู้ดูแลระบบ (`isAdmin.js`) และสคริปต์สร้างบัญชีแอดมินเริ่มต้น (`generateAdmin.js`)[cite: 2]

---

## เทคโนโลยีที่ใช้ (Tech Stack)

- **Backend:** Node.js, Express.js
- **Frontend / View Engine:** EJS (Embedded JavaScript Templates)
- **Database:** MongoDB (เชื่อมต่อผ่าน `config/db.js`)
- **Security:** `bcrypt` สำหรับเข้ารหัสรหัสผ่าน และระบบ Session/Authentication (`config/auth.js`)[cite: 2]

---

## วิธีการติดตั้งและใช้งาน (Installation)

1. **โคลนโปรเจกต์ (Clone Repository):**
   ```bash
   git clone <ลิงก์-Repository-ของคุณ>
   cd cafe-pos
