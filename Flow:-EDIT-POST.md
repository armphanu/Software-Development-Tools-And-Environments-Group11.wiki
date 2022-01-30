` Edit Post เป็นfeature สำหรับ user ที่ต้องการแก้ไขหรือลบโพสพูดคุยที่ได้เคยโพสลงไปในเว็บไซต์ `
* ### User flow
   ![User flow](https://www.img.in.th/images/0c117d31f691bce56a6156f6ef4f05e1.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดเข้าไปยังหน้าโปรไฟล์ของตนเองเพื่อเลือกดูโพสที่เคยสร้างทั้งหมด
   > * ผู้ใช้สามารถกดเลือกไอค่อนที่แสดงอยู่หลังโพสเพื่อแก้ไขโพสหรือลบโพส
   > * เมื่อผู้ใช้เลือกแก้ไขโพสหลังจากที่ผู้ใช้กรอกข้อมูลที่ต้องการแก้ไขเสร็จและกดยืนยันระบบจะพาไปยังหน้าหลักพร้อมโพสที่ได้รับการแก้ไข
   > * เมื่อผู้ใช้เลือกลบโพสและกดยืนยันระบบจะพาไปยังหน้าหลักพร้อมลบโพสที่ต้องการ
* ### UI flow
   ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Profile Page
   ![ui flow](https://www.img.in.th/images/93402e12326b454f1db72b438dd44366.png)
   ### Edit Post Page
   ![edit post page](https://www.img.in.th/images/885748dbfb62c5d718595d35aad11d95.png)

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
  ![frontend](https://www.img.in.th/images/c5aba17c6d23bc6e285f92c3ab0a8fa7.png)
### พัฒนาโดยใช้ vue
   ### Home.js (หน้า Home)
       หน้า home ใน flow ของ editpost ส่วนประกอบหลักๆจะมี hearder ที่มี logo ของเว็ป body ที่มีหัวข้อของโพสที่ user แต่ละคนโพสไว้
       right-menu มีปุ่มเพื่อกดไปยังหน้า profile
   ### Profile.js (หน้าโปรไฟล์ของ user)
       หน้าโปรไฟล์ของ user แต่ละคนในส่วนของ body จะมี post ที่ user แต่ละคนสร้างไว้และก็สามารถกดที่ button
       ที่อยู่ตรง post และไปยังหน้า editpost ได้
   ### Editpost.js (หน้าแก้ไขโพส)
       จะมี input เอาไว้ใส่รูปได้มี textfield ที่เอาไว้เขียนข้อความหรือ description ได้และมี button 2 ปุ่ม
       คือ 1.ปุ่มตกลง เอาไว้ยืนยันการ editpost 2.ปุ่มยกเลิก เอาไว้ยกเลิกการ editpost

  ### Backend
  ![ui flow](https://www.img.in.th/images/a8da657aeecaebbeb92fe41423957c16.png)
  ### Edit post API
  > เป็นapiสำหรับแก้ไขข้อมูลของโพสที่ผู้ใช้เคยโพสไปแล้ว
  * endpoint = /post/edit
  * request METHOD = PUT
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
   'response': 'Edit Post Sucess'
  }
  ```
  * พัฒนาโดยใช้ node.js
  
  ![ui flow](https://www.img.in.th/images/c054517162137af89f0a50ca6ba68ee9.png)
  ### Delete post API
  > เป็นapiสำหรับลบโพสที่เคยโพสไปแล้ว
  * endpoint = /post/delete/:id
  * id ที่ใช้ส่งไปนั้นคือ idของโพสที่ต้องการจะลบ
  * request METHOD = DELETE
  * response ในรูปแบบ JSON
  ```javascript
  {
   'status' : '200 OK',
   'response': 'DELETE Post Sucess'
  }
  ```
  * พัฒนาโดยใช้ node.js
  ![get post by id](https://www.img.in.th/images/465a97a210a7de4dc074f71c558495d3.png)
  ### Get postById API
  > เป็นapiสำหรับดึงรายละเอียดโพสจากไอดีของโพสนั้นๆ
  * endpoint = /post/:postId
  * postid ที่ใช้ส่งไปนั้นคือ idของโพสที่ต้องการดึงข้อมูล
  * request METHOD = GET
  * response ในรูปแบบ JSON
  ```javascript
  {
    "_id": {
         "$oid": "61b4ac548c67b0cc88c94708"
     },
    'userId': '61b4ac548c67b0cc88c94710',
    'title': 'ลดน้ำหนักอย่างไรให้มีประสิทธิภาพ',
    'description': 'ช่วยแนะนำวิธีลดน้ำหนักอย่างมีประสิทธิภาพหน่อยครับ',
    'image' : [image1, image2, image3],
    'like': 0,
    'report': 0,
    'comment':[
                {
                  'username': 'boy123',
                  'description': 'คำแนะนำดีมากครับ'
                },
                {
                  'username': 'mark_kung',
                  'description': 'สุดยอดมากครับ'
                }
              ]
  }
  ```
  * พัฒนาโดยใช้ node.js

  ![get post by id](https://www.img.in.th/images/a39946103c172e4c3e30760dbaba9381.png)
  ### Get postByUserId API
  > เป็นapiสำหรับเรียกดูโพสที่userที่loginมาเป็นคนโพส
  * endpoint = /post/user/:Id
  * Id คือ id ของuserแต่ละคน
  * request METHOD = GET
  * response ในรูปแบบ JSON
  ```javascript
  {
   'postId': ['61b4ac548c67b0cc88c94701', '61b4ac548c67b0cc88c94705'] 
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
    'userId': '61b4ac548c67b0cc88c94710',
    'title': 'ลดน้ำหนักอย่างไรให้มีประสิทธิภาพ',
    'description': 'ช่วยแนะนำวิธีลดน้ำหนักอย่างมีประสิทธิภาพหน่อยครับ',
    'image' : [image1, image2, image3],
    'like': 0,
    'report': 0,
    'comment':[
                {
                  'username': 'boy123',
                  'description': 'คำแนะนำดีมากครับ'
                },
                {
                  'username': 'mark_kung',
                  'description': 'สุดยอดมากครับ'
                }
              ]
   },
   {
    "_id": {
         "$oid": "61b4ac548c67b0cc88c94709"
     },
    'userId': '61b4ac548c67b0cc88c94711',
    'title': 'เพื่อนๆมีวิธีลดน้ำหนักกันยังไงบ้างครับ',
    'description': 'ผมลดน้ำหนักยังไงก็น้ำหนักเท่าเดิมครับ',
    'image' : [image1, image2, image3],
    'like': 0,
    'report': 0,
    'comment':[
                {
                  'username': 'boy123',
                  'description': 'ผมมีวิธีแนะนำครับ'
                },
                {
                  'username': 'mark_kung',
                  'description': 'เยี่ยม'
                }
              ]
   }
   ```

