# Frontend
![Frontend](https://cdn.discordapp.com/attachments/919938576190431314/947081275527823401/Screenshot_290.png)
### HTML
- เป็นส่วนที่ Vue นั้น Render ออกมาเป็น UI ที่เอาไว้ติดต่อกับ user
### App.vue
- เป็น Root ของหน้าทุกหน้า ที่จะแสดงผล Components ตามที่กำหนดผ่านตัว Router
### Router
- เป็นส่วนเอาไว้เก็บ path ซึ่ง path ที่เก็บจะนำไปเรียกใช้ในส่วนของ App.vue
### Home.vue
- เป็นหน้าแรกที่ user เห็น โดยที่จะแสดง post และ user ที่ match กับ tag ของ user
### Frontend
- เป็นหน้า Main ที่จะแสดง PostCard และ UserCard 
### IconButton
- เป็นปุ่มที่เอาไว้คลิกไปหน้า Profile โดยจะกำหนด Path ผ่านการ Routing เพื่อทำการ link ไปหน้าอื่นๆผ่านปุ่ม
### PostCard
- เป็นส่วนของpost ที่มี tag ของ post match กับ user ที่เข้ามาในระบบโดยจะเชื่อมต่อAกับ API เพื่อดึงข้อมูลที่ match กันมาแสดงผล 
โดยที่จะสามารถกดเข้าไปดูรายละเอียดของ title และ tag ได้
### UserCard
- เป็นส่วนของuser ที่มี tag ของ user match กับ user ที่เข้ามาในระบบโดยจะเชื่อมต่อกับ API เพื่อดึงข้อมูลที่ match กันมาแสดงผล
โดยที่จะสามารถกดเข้าไปดูรายละเอียดของ title และ tag ได้

### Profile.vue
- เป็นหน้าที่แสดงรายละเอียดของ User โดยจะมี tag ที่ user ได้ทำการเพิ่มไว้
### ButtontoEditProfile
- เป็นปุ่มที่เอาไว้คลิกไปหน้า EditProfile โดยจะกำหนด Path ผ่านการ Routing เพื่อทำการ link ไปยังหน้าอื่นๆผ่านปุ่ม
### EditProfile.vue
- เป็นหน้าที่เอาไว้สำหรับแก้ไขรายละเอียดของ user และเพิ่ม-ลบ tag
### DropdownSelectTag
- เป็นส่วนที่เอาไว้สำหรับเลือก tag ที่เป็น default ของระบบ
### TextInputCustomTag
- เป็นส่วนที่เอาไว้สร้าง tag ใหม่เองที่นอกเหนือไปจาก default tag ที่มีในระบบ
### ButtonChange
- เป็นปุ่มที่จะทำการ update ข้อมูลที่ทำการแก้ไขไปไม่ว่าจะเป็นในส่วนของรายละเอียด user หรือ tag


***

# Backend
![Backend](https://media.discordapp.net/attachments/919938576190431314/947081242061471764/Screenshot_291.png?width=1058&height=595)
### API Get Post By UserId
- Controller Layer
   > เป็น api เอาของหน้า HomePage ที่เอาไว้สำหรับ matching post กับ user โดยมีการรับข้อมูลและส่งข้อมูลให้กับฝั่งของ user โดยข้อมูลที่จะทำการรับก็คือ Id ของ User และส่ง post ที่มี tag ตรงกับ user ไปยัง frontend

- Service Layer
   > เป็น api ของหน้า home.vue โดยจะรับ Id ของ User และนำไปหาใน database ว่า user นั้นมี tag อะไรบ้างและนำ tag ที่ได้ไปค้นหาใน database 
ส่วนของ Post โดยจะค้นหา Post ที่มี tag ตรงกับ user มากที่สุดก่อน และจะเก็บไว้ใน list แล้วหลังจากนั้นจทำะการส่ง list ไปยัง frontend ในรูปแบบของ json ดังนี้

    ```javascript
    [{
      'title': 'วิธีลดน้ำหนักแบบรวดเร็ว',
      'description': 'การลดน้ำหนักแบบรวดเร็ว.....',
      'tag': ['ลดน้ำหนัก'],
    }]
    ```

- Repository
   > เป็นส่วนที่ดึงข้อมูลที่ต้องการจาก database

### API Get User By UserId
- Controller Layer
   > เป็น api เอาของหน้า HomePage ที่เอาไว้สำหรับ matching user กับ user โดยมีการรับข้อมูลและส่งข้อมูลให้กับฝั่งของ user โดยข้อมูลที่่จะทำการรับก็คือ Id ของ User
และส่ง user ที่มี tag ตรงกับ user ไปยัง frontend

- Service Layer
   > เป็น api ของหน้า home.vue โดยจะรับ Id ของ User และนำไปหาใน database ว่า user นั้นมี tag อะไรบ้างและนำ tag ที่ได้ไปค้นหาใน database 
ของ User โดยจะค้นหา user ที่มี tag ตรงกับ user มากที่สุดก่อน และจะเก็บไว้ใน list แล้วหลังจากนั้นจทำะการส่ง list ไปยัง frontend ในรูปแบบของ json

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

- Repository
   > เป็นส่วนที่ดึงข้อมูลที่ต้องการจาก database