# Lab L3 · answers.md (TH)

ชื่อ-สกุล: Achira Kansuwan
รหัสนักศึกษา: 67111823
ลิงก์ repo: https://github.com/achiraka-create/lab03_register


Q1 · Requirement → โค้ด
เลือก AC3 ในฟังก์ชัน validateStudentId() บรรทัดที่ 29 ตรวจสอบว่าเป็นตัวเลขหรือไม่ และบรรทัดที่ 31–33 ตรวจสอบความยาว 7–10 หลัก โดยมี Test AC3: 6 and 11 digits are rejected, 7 and 10 are OK ตรวจสอบความยาว

ถ้าต้องการรหัส 8 หลักพอดี ให้แก้เงื่อนไขเป็น text.length != 8 และเปลี่ยนข้อความ Error ให้ตรงกับเงื่อนไขใหม่
Q2 · Event flow
เมื่อกด Register จะเรียก _register() จากนั้น validate() จะตรวจสอบข้อมูลทุกช่อง ถ้าข้อมูลถูกต้องจะตัดช่องว่าง เพิ่มตัวนับ แสดง SnackBar และล้างช่องกรอกทั้งหมด

_count++ ต้องอยู่ใน setState() เพราะต้องอัปเดตตัวนับบนหน้าจอ ส่วน SnackBar ไม่ต้อง เพราะ ScaffoldMessenger จัดการแสดงผลเอง
Q3 · ลำดับการตรวจและค่าขอบ
ตรวจจากช่องว่างก่อน ตามด้วยการตรวจตัวเลขและความยาว เพื่อให้แสดงข้อความ Error ตรงกับปัญหา
- Year: 0 ไม่ผ่าน และ 1 ผ่าน
- Student ID: 6 หลักไม่ผ่าน และ 7 หลักผ่าน
เลือกค่าเหล่านี้เพราะเป็นค่าที่อยู่ตรงขอบเขตระหว่างข้อมูลที่ยอมรับและไม่ยอมรับ
ตารางทดสอบ
ประเภท	Input หรือการกระทำ	ผลที่คาดหวัง	ผลจริงจาก GitHub Actions
AC1	ทุกช่องว่าง	Required 4 ช่อง ไม่มี SnackBar	ผ่าน
AC2	Name Nok	Registered: Nok (6612345)	ผ่าน
AC3	ID 66a2345	Digits only	ผ่าน
AC3	ID 661234	Must be 7–10 digits	ผ่าน
AC4	Email nok@mail	Invalid email	ผ่าน
AC5	Year 0 และ 9	Must be 1–8	ผ่าน
AC5	Year 1 และ 8	ยอมรับข้อมูล	ผ่าน
AC6	กรอกถูกทุกช่อง	แสดง SnackBar ล้างข้อมูล และ Registered: 1	ผ่าน
สรุปผล GitHub Actions: ผ่าน 13/13 Tests

การใช้ AI
ใช้ ChatGPT ช่วยอธิบายโค้ด แก้ไข Error แนะนำขั้นตอนการทดสอบ และช่วยเรียบเรียงคำตอบ โดยผมเป็นผู้รันโปรแกรมและตรวจสอบผลด้วยตนเอง