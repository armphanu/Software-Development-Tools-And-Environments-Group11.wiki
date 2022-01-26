` Create Schedule เป็นfeature สำหรับ user ที่ต้องการสร้างตารางเวลาเพื่อกำหนดเวลาในการออกกำลังหาย `
* ### User flow
   ![User flow](https://www.img.in.th/images/7c161473d1c883ff3c7dcb435db499ac.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดปุ่มจัดการตารางเวลาเพื่อเข้าสู่หน้าตารางเวลาออกกำลังกาย
   > * ผู้ใช้สามารถเลือกได้ว่าจะจัดตารางเวลาตามที่เว็บไซต์กำหนดหรือต้องการจัดการเวลาด้วยตนเอง
* ### UI flow
   ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Shedule Page 
   ![ui flow](https://www.img.in.th/images/a97aa750d08053c09a03107c041fd880.png)
* ### Acceptance test
   | case no | case name | case description | input : select schedule (option select this or custom) (select 1-7) | input : day per week(0-7)| input : min per day| expected result |
   | ---------------- | ------------- | -------------------------- | ------------------| ------------- | ------------- |  ------------- |
   | 1  | create fail  | ไม่เลือกอะไรเลย ||||error message : : please set your schedule|
   | 2  | create fail  | เลือกเวลาเกินความเป็นจริง ||5|2000|error message :: 1 day only have 1440 min|
   | 3  | create success  | create success by select schedule |5|||table of schedule|
   | 4  | create fail  ||11|50||error message :: 1week only have 7 days|
   | 5  | create  fail  |เลือก schedule นอกเหนือจากที่กำหนด|8|||error message :: schedule only have 1-7 options|

* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/9d6e4c199958c50ff81f9a592edf86cd.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/75a47f27c4d02b2a8c9818407a5080e6.png)
  
