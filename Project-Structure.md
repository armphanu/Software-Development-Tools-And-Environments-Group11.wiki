## Frontend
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
- เป็นปุ่มที่จะทำการ update ข้อมูลที่ทำการแก้ไขไปไม่ว่าจะเป็นในส่วนของรายละเอียด user หริอ tag