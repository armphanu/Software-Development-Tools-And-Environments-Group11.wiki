` Matching post or user เป็นfeature สำหรับ การ matching กับ post or user กับ tag ที่ user เพิ่มลงไป เพื่อง่ายต่อการค้นหา post หรือ user ที่มีปัญหาที่คล้ายกับตัว user เอง `
* ### User flow
   ![User flow](https://media.discordapp.net/attachments/933351742496710728/937635630412886016/unknown.png?width=1106&height=151)
  > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดปุ่มโปรไฟล์เพื่อเปิดเข้าไปยังหน้าโปรไฟล์หลักของตนเอง
   > * ผู้ใช้กดปุ่มแก้ไขโปรไฟล์เพื่อเปิดหน้าแก้ไขโปรไฟล์และเพิ่ม tag ที่ตนเองสนใจลงไป
   > * เมื่อเพิ่ม tag ที่สนใจเสร็จสิ้นผู้ใช้ทำการกดปุ่มยืนยันและกลับมาที่หน้าโปรไฟล์พร้อมกับ tag ที่ user สนใจมาโชว์ยังหน้า profile
   > * ผู้ใช้กดกลับไปยังหน้า Home เพื่อดู post หรือ user ที่ matching กับ tag ที่ user ใส่ลงไป
* ### UI flow
   ### Home Page
   ![ui flow](https://cdn.discordapp.com/attachments/942379736447991810/942380046260264990/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Profile Page
   ![ui flow](https://cdn.discordapp.com/attachments/942379736447991810/942380163952439336/93402e12326b454f1db72b438dd44366.png)
   ### Edit Profile Page
   ![Edit](https://cdn.discordapp.com/attachments/942379736447991810/942380272991748166/55566e88a3e05c34eea98991d8f7818a.png)

* ### Acceptance test
   | case no | case name | case description |input : Tag(length <= 20)|expected result |
   |------------- |------------- |------------- |------------- |------------- |
   | 1  |show success|show success|ออกกำลังกายลดต้นขา|หน้า home โชว์ user หรือ post ที่มี tag การออกกำลังกายลดต้นขา|
   | 2  |edit fail|ช่อง input เพิ่ม tag เกิน20ตัวอักษร|ออกกำลังกายเพื่อลดหน้าท้อง|aleart message: tag เกิน 20 ตัวอักษร|
   | 3  |edit fail|ช่อง input ใส่ tag เป็น space bar|" "|aleart message: ไม่สามารถใส่ tag เป็นช่องว่างได้|
   | 4  |show success|ไม่มีการเลือก tag หรือใส่ tag ในช่อง input||หน้า home โชว์ user หรือ post ที่มีทั้งในระบบ|
* ### Technical
  ### Frontend
  ![ui flow1](https://cdn.discordapp.com/attachments/942379736447991810/942380360757563452/c21d051be36fcc8f5c7cc1b5e6aebbf2.png)

  ### พัฒนาโดยใช้ vue
   ### Home.js (หน้า Home)
       หน้า home ในflowของ Matching post or user ในส่วนหลักๆก็จะมี nav-bar ที่มีปุ่มเพื่อกดไปยังหน้า profile และ icon ไปยังหน้า home และ ในส่วนของ
       body ที่จะโชว์ post หรือ user ที่ matching กับ tag ที่ user ตั้งไว้
   ### Profile.js (หน้าโปรไฟล์)
       หน้า Profile ในส่วนของ body จะมีปุ่ม Edit profile เพื่อไปเพิ่ม tag ในหน้า edit profile 
   ### Edit Profile.js (หน้าแก้ไขโปรไฟล์)
       หน้า Edit Profile ในส่วนของ body จะมี icon-dropdown ที่สามารถ เลือก tag ในลักษณะ dropdown ได้ และจะมี text input ที่สามารถเพิ่ม tag เองได้

  ### Backend
   ![matchingapi](https://cdn.discordapp.com/attachments/942379736447991810/942380399181561896/MP.PNG)
    ### Matching post API
    > เป็นapiสำหรับแมชโพสตามtagของโพสกับtagที่userสนใจ
    * endpoint = /post/:id
    > :id = userId
    * request METHOD = GET 
    * request body ในรูปแบบ JSON 
    ```javascript
    [{
      'title': 'วิธีลดน้ำหนักแบบรวดเร็ว',
      'description': 'การลดน้ำหนักแบบรวดเร็ว.....',
      'tag': ['ลดน้ำหนัก'],
    }]
    ```
    ![matchinguserapi](https://cdn.discordapp.com/attachments/942379736447991810/942380399395495936/Mu.PNG)
    ### Matching user API
    > เป็นapiสำหรับแมชuserตามtagของuserคนอื่นกับtagที่userสนใจ
    * endpoint = /user/:id
    > :id = userId
    * request METHOD = GET 
    * request body ในรูปแบบ JSON 
    ```javascript
    [{
      user_name: String,
      password: String,
      phone_number: String,
      email: String,
      first_name: String,
      last_name: String,
      tag: Array
    }]
    ```
    ### Database 
    * ใช้mongodbในการเก็บข้อมูลของpostและuser
   ### postDB
   ![matchinguserapi](https://cdn.discordapp.com/attachments/942379736447991810/942429319450493018/postDB.PNG)
   ### userDB
   ![matchinguserapi](https://cdn.discordapp.com/attachments/942379736447991810/942429319744090182/userDB.PNG)