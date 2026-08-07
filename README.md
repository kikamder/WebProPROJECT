# 🎟️ Ticket Management System

> **ระบบจัดการและแจ้งซ่อมปัญหาภายในองค์กร**  
> *โปรเจกต์รายวิชา Web Programming (ระยะเวลาพัฒนา 2 สัปดาห์)*

---

## 📖 เกี่ยวกับโปรเจกต์ (Overview)

 โปรเจกต์นี้จัดทำขึ้นเพื่อการศึกษาและฝึกฝนทักษะการพัฒนาเว็บแอปพลิเคชัน โดยพัฒนาระบบด้วยตนเองเป็นหลัก และใช้ AI เป็นเครื่องมือช่วยในการค้นคว้า ตรวจสอบแนวทาง และปรับปรุงโค้ดในบางส่วน

ตัวระบบถูกออกแบบมาเพื่อช่วยลดความซับซ้อนและเพิ่มประสิทธิภาพในการรับเรื่องและแก้ไขปัญหาต่างๆ ภายในองค์กร โดยเน้นการออกแบบและสถาปัตยกรรมฝั่ง **Backend** เป็นสำคัญ

## หน้าคร่าวๆภายในเว็ป
**หน้า Home สำหรับแอดมิน และแตกต่างกันไปในแต่ละบทบาท**
<img width="1687" height="934" alt="image" src="https://github.com/user-attachments/assets/2e6468f9-6175-4915-aaf6-0c42348e856f" />

**หน้าแสดงรายการปัญหาทั้งหมดในระบบ**
<img width="1893" height="853" alt="image" src="https://github.com/user-attachments/assets/92c0312d-ef24-4d47-869c-eeaae1746405" />

**หน้าแสดงรายละเอียดของปัญหานั้นๆ โดยหากเป็นบทบาทของช่างเทคนิค จะสามารถกดงานและอัปเดตความคืบหน้าได้ในหน้านี้**
<img width="1005" height="539" alt="image" src="https://github.com/user-attachments/assets/54cbfeec-be1b-4439-9419-d98a5070b380" />



---

## 👥 บทบาทในระบบ (User Roles & Features)

ระบบรองรับการทำงานผ่าน **3 บทบาทหลัก** เพื่อให้ครอบคลุม Workflow การทำงานจริง:

* **👤 ผู้ใช้งานทั่วไป (User / Employee)**
  * แจ้งปัญหาที่พบภายในองค์กรพร้อมระบุหมวดหมู่ (`Category`) เพื่อความรวดเร็วในการจัดสรรงาน
  * ติดตามสถานะของตั๋วแจ้งซ่อม (`Ticket Status`) ได้แบบ Real-time

* **🛠️ ผู้ดูแลระบบ (Admin / Dispatcher)**
  * ตรวจสอบและบริหารจัดการรายการแจ้งปัญหาทั้งหมดในระบบ
  * มอบหมายงาน (`Assign Ticket`) ให้กับช่างเทคนิคที่เหมาะสม

* **🔧 ช่างเทคนิค (Technician)**
  * รับทราบและกดรับงานที่ได้รับมอบหมาย
  * อัปเดตสถานะการแก้ไขปัญหา *(รองรับการร่วมกันแก้ไขปัญหา 1 รายการโดยช่างหลายคน - Multi-technician support)*

---

## 🎯 จุดประสงค์การเรียนรู้ (Key Learnings)

* ⚙️ **Backend-First Architecture:** เข้าใจการทำงานเชิงลึกของฝั่งเซิร์ฟเวอร์ การจัดการ Business Logic และ Data Flow อย่างเป็นระบบ
* 🗄️ **Relational Database & Complex SQL:** ฝึกฝนการออกแบบ Database Schema การจัดการ Relational Data และการเขียนคำสั่ง SQL เพื่อทำ CRUD Operations ร่วมกับ PostgreSQL
* 🧰 **Tooling & API Testing:** ฝึกใช้งาน Developer Tools และ Framework ต่างๆ ในการพัฒนาและทดสอบระบบ

---

## 🛠️ Tech Stack & Tools

| Category | Technology / Tool |
| :--- | :--- |
| **Languages** | `JavaScript` (Node.js / Express.js) • `SQL` |
| **Database** | `PostgreSQL` |
| **Database Tool** | `pgAdmin 4` |
| **API Testing** | `Postman` |

---


