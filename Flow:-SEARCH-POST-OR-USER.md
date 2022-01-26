` Search Post/User เป็นfeature สำหรับ user ที่ต้องการค้นหาสมาชิกเพื่อติดตามหรือโพสภายในเว็บไซต์ `
* ### User flow
   ![User flow](https://www.img.in.th/images/8aeeb47d3ae254f405b0d11c5fa962a2.png)
 > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดแถบบาร์ด้านบนเพื่อพิมหัวข้อโพสหรือชื่อบุคคลที่ต้องการค้นหา
   > * เมื่อใส่ข้อมูลเสร็จสิ้นผู้ใช้ทำการกดปุ่มยืนยันหน้าหลักจะทำการแสดงผลบุคคลและโพสที่ค้นหาโดยสามารถเลือกประเภทเฉพาะได้ผ่านทางแถบด้านซ้ายบน
* ### UI flow
   ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Search Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)

* ### Acceptance test
   | case no | case name | case description |input : username or title | expected result |
   | ---------------- | ------------- | ------------- | ------------------|  ------------- |
   | 1  | seach success  | seach success|Thanawat|ขึ้นuserหรือpost จากคำที่เราใช้ค้นหา|

* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/6d4ca350f65996449efe8280735c5113.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/a5d4ef0a1c666375c56fc0a8749cc703.png)