` Like/Comment/Report Post เป็นfeature สำหรับ user ที่ต้องการโต้ตอบกับโพสโดยการกดถูกใจ คอมเม้น หรือ กดรายงานโพส `
* ### User flow
   ![User flow](https://www.img.in.th/images/b6075d26e90ecf9a3b1d2071e0a3ead0.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดเลือกโพสที่ต้องการหลังจากนั้นจะเข้าสู่โพส
   > * ผู้ใช้ทำการกรอกข้อความที่ต้องการบอกถึงปัญหาของโพสและกดยืนยัน
   > * ผู้ใช้ทำการกดหัวใจที่ด้านล่างโพสเพื่อกดถูกใจโพส
   > * ผู้ใช้ทำการกรอกข้อความที่ต้องการส่งด้านล่างโพสเพื่อโต้ตอบโพสด้วยข้อความและกดรูปจดหมายเพื่อส่ง
* ### UI flow
   ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Post Information Page
   ![ui flow](https://www.img.in.th/images/0fc9107c86cde29b039cee9a93fd8ff7.png)
* ### Acceptance test
   | case no | case name | case description | input description (optional) | expected result |
   | --- | --- | --- | ---| -- |
   | 1  | comment success | comment success |cool!! | แสดงcommentในโพส |
   | 2  | like success | like success || โชว์ว่าlikeแล้ว + จำนวนlikeเพิ่มขึ้น |
   | 3  | report success | report success || alert message: done |
  ### Frontend
  ![ui flow](https://www.img.in.th/images/90489882a3b226bde0d508ed0b6da441.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/a94fc594633ca9db2f0929a482dd9bfa.png)