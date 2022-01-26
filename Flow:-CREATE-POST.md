` Create Post เป็นfeature สำหรับ user ที่ต้องการสร้างโพสพูดคุยหรือสอบถามเกี่ยวกับการออกกำลังกายกับสมาชิกภายในเว็ป `
* ### User flow
   ![User flow](https://www.img.in.th/images/06a77482f65a303aae05fe9ec8942e9a.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดปุ่มสร้างโพสเพื่อสร้างโพสสำหรับพูดคุย/สอบถาม
   > * ผู้ใข้ทำการเขียนรายละเอียดที่ต้องการจะโพสลงไปสิ่งที่สามารถใส่ได้ ได้แก่ 1. หัวข้อ 2. รายละเอียด 3. รูปภาพประกอบ
   > * เมื่อใส่ข้อมูลเสร็จสิ้นผู้ใช้ทำการกดปุ่มสร้างโพสและกับไปยังหน้าหลักจะสังเกตเห็นโพสที่เราสร้างขึ้นมาใหม่ได้ที่หน้าหลัก
* ### UI flow
   ### Home Page
   ![Home Page](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Create Post Page
   ![Create Post Page](https://www.img.in.th/images/dbba14df253568c78f98b270f7a363e8.png)

* ### Acceptance test
   | case no | case name | case description |input : title (0 < length <= 50)| input : description (optional)| input : picture (optional)| expected result |
   | ---------------- | ------------- | ------------- | ------------------| ------------- | ------------- |  ------------- |
   | 1  | create success  | create success|วิธีออกกำลังกายแบบง่าย|ขอวิธีออกกำลังกายแบบง่าย||โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 2  | create success  | create success|วิธีออกกำลังกายแบบง่าย|| ใส่รูป |โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 3  | create success  | create success|วิธีการลดน้ำหนัก|||โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 4  | create success  |create success|วิธีการรักษาสุขภาพ|อยากมีสุขภาพที่ดีตลอดทั้งปี| ใส่รูป |โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 5  | create fail  |ไม่ใส่title||อยากลดความอ้วนภาบใน1วันครับพี่ๆ||alert message : Please fill the title|
   | 6  | create fail  |ใส่title เกิน 50 ตัวอักษร|อยากถามกำลังใจจากเพื่อนๆที่เพิ่งเริ่มออกกำลังกายหน่อยค่ะ ออกกำลังกายเพื่ออะไรกันบ้างคะ|||alert message : More than 50 characters|
   | 7  | create fail  |พิมพ์ spacebar ที่ title อย่างเดียว|" "|วิธีออกกำลังกาย||alert message: Please fill the title|
* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/20331005489d528e5592b486a000d067.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/f3837142db14d3293fa10ba697a82dad.png)
  ### ประกอบด้วย api 1 ตัวคือ Create post API
  * endpoint = /post/create
  * request METHOD = POST 
  * request body ในรูปแบบ JSON 


  ```javascript
  {
   'title' : 'ลดน้ำหนักอย่างไรให้มีประสิทธิภาพ',
   'description': 'ช่วยแนะนำวิธีลดน้ำหนักอย่างมีประสิทธิภาพหน่อยครับ',
   'picture':[image1, image2, image3]
  }
  ```
  * response ในรูปแบบ JSON
  ```javascript
  {
   'status' : '200 OK',
   'response': 'Create Post Sucess'
  }
  ```
  * พัฒนาโดยใช้ node.js
  ### DATABASE
  * ใช้ mongoDB ในการเก็บข้อมูล
  * document ที่ใช้ในflowนี้มี 1 document คือ post document

  ` ตัวอย่าง post document `
   ```javascript
   {
    "_id": {
         "$oid": "61b4ac548c67b0cc88c94708"
     },
    'title': 'ลดน้ำหนักอย่างไรให้มีประสิทธิภาพ',
    'description': 'ช่วยแนะนำวิธีลดน้ำหนักอย่างมีประสิทธิภาพหน่อยครับ',
    'image' : [image1, image2, image3]
   },
   {
    "_id": {
         "$oid": "61b4ac548c67b0cc88c94709"
     },
    'title': 'เพื่อนๆมีวิธีลดน้ำหนักกันยังไงบ้างครับ',
    'description': 'ผมลดน้ำหนักยังไงก็น้ำหนักเท่าเดิมครับ',
    'image' : [image1, image2, image3]
   }
   ```

  

