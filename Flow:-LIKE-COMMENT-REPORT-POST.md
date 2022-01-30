` Like/Comment/Report Post เป็นfeature สำหรับ user ที่ต้องการโต้ตอบกับโพสโดยการกดถูกใจ คอมเม้น หรือ กดรายงานโพส `
* ### User flow
   ![User flow](https://www.img.in.th/images/b6075d26e90ecf9a3b1d2071e0a3ead0.png)
   > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดเลือกโพสที่ต้องการหลังจากนั้นจะเข้าสู่โพส
   > * ผู้ใช้ทำการกดรายงานปัญหาของโพสและกดยืนยัน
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
  ![ui flow](https://www.img.in.th/images/6db0814f52e91a3d1bb8b849d35318e1.png)
### พัฒนาโดยใช้ vue
   ### Home.js (หน้า Home)
        หน้า home ใน flow ของ like/commend/report ส่วนประกอบหลักๆจะมี hearder ที่มี logo ของเว็ป body ที่มีหัวข้อของโพส
        ที่ user แต่ละคนโพสไว้และสามารถกดเข้าไปใน post ของแต่ละอันได้เพื่อไปยังหน้า postinformation
   ### Postinformation.js (หน้ารายละเอียดของpost)
       หน้ารายละเอียดของ post แต่ละโพสในส่วนของ body จะมี textfield ให้เอาไว้ใส่ commend และมี
       icon button 2 ปุ่ม สำหรับกด likepost และ reportpost

  ### Backend
  ![ui flow](https://www.img.in.th/images/e375126784a58030bebcf093919cef77.png)
  ### Create post API
  > เป็นapiสำหรับเเพิ่มจำนวนlike สำหรับโพสที่ถูกกดlike
  * endpoint = /post/like/:Id
  * parameter Id คือidของโพสที่ถูกกดlike
  * request METHOD = PUT 
  * response ในรูปแบบ JSON
  ```javascript
  {
   'status' : '200 OK',
   'response': 'Like Post Sucess'
  }
  ```
  * พัฒนาโดยใช้ node.js

  ![ui flow](https://www.img.in.th/images/eaca9b8b530706b46fef6d52625843c1.png)
  ### Report post API
  > เป็นapiสำหรับคนที่ต้องการรายงานโพสต่างๆ
  * endpoint = /post/report/:Id
  * parameter Id คือidของโพสที่ถูกกดreport
  * request METHOD = PUT 
  * response ในรูปแบบ JSON
  ```javascript
  {
   'status' : '200 OK',
   'response': 'Report Post Sucess'
  }
  ```
  * พัฒนาโดยใช้ node.js

  ![ui flow](https://www.img.in.th/images/78beb11c01a2dbfa3e54aa6b50b81b51.png)
  ### Comment post API
  > เป็นapiสำหรับเก็บการcomment ในแต่ละโพส
  * endpoint = /post/comment
  * request METHOD = PUT
  * request body ในรูปแบบ JSON 


  ```javascript
  {
   'postId' : '12345678910',
   'description': 'ช่วยแนะนำวิธีลดน้ำหนักอย่างมีประสิทธิภาพหน่อยครับ',
   'username':'lnwza'
  }
  ```
  * response ในรูปแบบ JSON
  ```javascript
  {
   'status' : '200 OK',
   'response': 'ADD Comment Post Sucess'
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