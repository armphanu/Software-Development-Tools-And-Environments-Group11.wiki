` Follow User เป็นfeature สำหรับ user ที่ต้องจะติดตามสมาชิกอื่นภายในเว็ปไซต์ `
* ### User flow
   ![User flow]( https://www.img.in.th/images/01cda3ab29073d4d7610b7357599fde2.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดแถบบาร์ด้านบนเพื่อพิมหัวข้อโพสหรือชื่อบุคคลที่ต้องการค้นหา
   > * เมื่อใส่ข้อมูลเสร็จสิ้นผู้ใช้ทำการกดปุ่มยืนยันหน้าหลักจะทำการแสดงผลบุคคลและโพสที่ค้นหาโดยสามารถเลือกประเภทเฉพาะได้ผ่านทางแถบด้านซ้ายบน
   > * ผู้ใช้กดเข้าไปยังโปรไฟล์ที่ต้องการติดตาม
   > * ผู้ใช้กดปุ่มติดตามภายในหน้าโปรไฟล์ของบุคคลที่เลือก
* ### UI flow
   ### Home page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Search Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Profile Page
   ![ui flow](https://www.img.in.th/images/93402e12326b454f1db72b438dd44366.png)
* ### Acceptance test
   | case no | case name | case description | expected result |
   | --- | --- | --- | ---|
   | 1  | follow success | กดปุ่ม follow  | เปลี่ยนสถานะคนที่กด follow เป็น followed |
   | 2  | follow fail | กดปุ่ม recommed | ไม่เปลี่ยนสถานะคนที่กด follow เป็น followed |
* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/8848084c78c9be327341f46ad82ce051.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/d03f0507a35b459c73144cd2d82f3a3f.png)
