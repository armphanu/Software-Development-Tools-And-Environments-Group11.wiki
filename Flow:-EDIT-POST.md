` Edit Post เป็นfeature สำหรับ user ที่ต้องการแก้ไขหรือลบโพสพูดคุยที่ได้เคยโพสลงไปในเว็บไซต์ `
* ### User flow
   ![User flow](https://www.img.in.th/images/0c117d31f691bce56a6156f6ef4f05e1.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดเข้าไปยังหน้าโปรไฟล์ของตนเองเพื่อเลือกดูโพสที่เคยสร้างทั้งหมด
   > * ผู้ใช้สามารถกดเลือกไอค่อนที่แสดงอยู่หลังโพสเพื่อแก้ไขโพสหรือลบโพส
   > * เมื่อผู้ใช้เลือกแก้ไขโพสหลังจากที่ผู้ใช้กรอกข้อมูลที่ต้องการแก้ไขเสร็จและกดยืนยันระบบจะพาไปยังหน้าหลักพร้อมโพสที่ได้รับการแก้ไข
   > * เมื่อผู้ใช้เลือกลบโพสและกดยืนยันระบบจะพาไปยังหน้าหลักพร้อมลบโพสที่ต้องการ
* ### UI flow
   ![ui flow](https://www.img.in.th/images/c48dbd6a53330b67877ede7b6ae38a1e.png)
   ### Profile Page
   ![ui flow](https://www.img.in.th/images/f0bebb4bbdc2690dbd2c39da30122ea0.png)

* ### Acceptance test
   | case no | case name | case description | input : title (0 < length <= 50) | input : description (optional)| input : picture (optional)| expected result |
   | ---------------- | ------------- | ------------- | ------------------ | ------------- | ------------- |  ------------- |
   | 1  | edit success  | edit success|อยากลดน้ำหนักทำยังไงดี|||edit post show on home page|
   | 2  | edit success  | edit success|อยากลดน้ำหนักภายใน 30 วัน|ขอข้อมูลดีๆด้วยครับ||edit post show on home page|
   | 3  | edit success  | edit success|อยากลดน้ำหนักง่ายๆภายใน 10 วัน||ใส่รูป|edit post show on home page|
   | 4  | edit success  |edit success|อยากลดน้ำหนักง่ายๆภายใน 10 วัน|ขอข้อมูลที่ใช้งานได้จริงด้วยครับ|ใส่รูป|edit post show on home page|
   | 5  | edit fail  |ไม่ใส่title||อยากลดความอ้วนภาบใน1วันครับพี่ๆ||error massage :: please fill the  title|
   | 6  | edit fail  |ใส่title เกิน 50 ตัวอักษร|อยากลดน้ำหนักง่ายๆภายใน 10 วันอยากลองใช้ท่าทางอื่นๆในการออกกำลังกายด้วยครับ|||alert message : More than 50 characters|
   | 7  | edit fail  |พิมพ์ spacebar ที่ title อย่างเดียว|" "|วิธีออกกำลังกาย||alert message: Please fill the title|
   | 8  | delete success  |กดปุ่ม ลบโพส||||post gone|
   | 9  | delete fail  |cannot delete post||||post not delete|

* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/414840b7616f327be4bef7f64105d084.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/6d978b4fbe802aa0176f2a46235db5c8.png)



