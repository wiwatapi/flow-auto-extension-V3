# 🎨 Flow Auto V3 - Google Labs Flow Automation

**Flow Auto V3** คือ Chrome Extension ประสิทธิภาพสูงสำหรับผู้ใช้งาน [Google Labs Flow](https://labs.google) ช่วยเปลี่ยนกระบวนการสร้างภาพ (Image Generation) และการเขียน Prompt ให้เป็นระบบอัตโนมัติ มาพร้อมกับอินเทอร์เฟซแบบ Side Panel ที่ทันสมัย

![Flow Auto V3 UI](flow-auto-extension-V3.png)

## ✨ ฟีเจอร์หลัก (Key Features)

* **🖥️ Unified Side Panel:** ใช้งานง่ายผ่านหน้าต่างควบคุมด้านขวา โดยไม่ต้องสลับแท็บไปมา
* **🖼️ Image-to-Prompt (Captioning):**
    * เลือกโฟลเดอร์รูปภาพต้นฉบับ
    * ระบบจะอ่านรูปภาพและสร้าง Prompt ให้โดยอัตโนมัติ (Captioning)
    * บันทึก Prompts ทั้งหมดลงไฟล์ `.txt` หรือส่งไปเจนรูปต่อได้ทันที
* **🚀 Bulk Auto-Generation:**
    * รองรับ Multi-line Prompts (1 บรรทัด = 1 คำสั่ง)
    * โหลดไฟล์ Prompts จาก `.txt` ได้
    * ตั้งค่า Loop (จำนวนซ้ำ) และ Delay (เวลารอ) เพื่อป้องกัน Rate Limit
* **📥 Smart Auto-Download:** ดาวน์โหลดรูปภาพที่สร้างเสร็จลงเครื่องให้อัตโนมัติ พร้อมตั้งชื่อไฟล์แยกตามเวลา
* **📝 Activity Log:** แสดงสถานะการทำงานแบบ Real-time พร้อมปุ่ม Copy Log

## ⚙️ การติดตั้ง (Installation)

เนื่องจากเป็นเครื่องมือสำหรับนักพัฒนา คุณสามารถติดตั้งได้ผ่าน Developer Mode:

1.  ดาวน์โหลดหรือ Clone repository นี้ลงในเครื่อง
2.  เปิด Google Chrome และไปที่ `chrome://extensions/`
3.  เปิดสวิตช์ **Developer mode** ที่มุมขวาบน
4.  คลิกปุ่ม **Load unpacked**
5.  เลือกโฟลเดอร์โปรเจกต์ **Flow Auto V3**
6.  ไอคอน 🎨 จะปรากฏที่ Toolbar

## 🚀 วิธีใช้งาน (Usage)

1.  เปิดเว็บไซต์ [Google Labs Flow](https://labs.google)
2.  คลิกที่ไอคอน Extension 🎨 เพื่อเปิด **Side Panel**
3.  **โหมดสร้าง Prompt จากรูป (Captioning):**
    * คลิก "เลือกโฟลเดอร์รูปภาพ"
    * กดปุ่ม "▶ สร้าง Captions" เพื่อดึง Prompt
    * หรือกด "🎨 สร้าง Captions + เจนรูป" เพื่อทำ Flow ต่อเนื่องทันที
4.  **โหมดสร้างภาพ (Generation):**
    * ใส่ Prompt ในช่องข้อความ (หรือโหลดไฟล์)
    * ตั้งค่า Delay และจำนวนซ้ำ
    * กด "🚀 เริ่มสร้างรูป"

## 🛠️ Tech Stack
* **Manifest V3:** มาตรฐานใหม่ของ Chrome Extension
* **Content Scripts & Injection:** เทคนิคการฝัง UI ลงในหน้าเว็บเป้าหมาย
* **File System Access API:** สำหรับการอ่าน/เขียนไฟล์ในเครื่องผู้ใช้

---
*Disclaimer: This project is for educational purposes and workflow optimization. Not affiliated with Google.*