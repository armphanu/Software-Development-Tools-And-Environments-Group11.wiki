กลุ่มเรานำ Dockerfile instructions ที่แนะนำมาใช้2ข้อได้แก่
1. FROM เลือกใช้ version image เป็น alpine image ตาม best practices ทั้งหมดเพราะ มีการควบคุมที่แน่นหนาและมีขนาดเล็ก
2. WORKDIR สร้างpathขึ้นเพื่อให้ง่ายต่อการจัดการและทำงาน