` Edit Profile เป็นfeature สำหรับ user ที่ต้องการแก้ไขข้อมูลส่วนตัว `
* ### User flow
   ![User flow](https://www.img.in.th/images/c349be60229261a6ac461de5f98dad51.png)
 > * ผู้ใช้เข้าสู่ระบบมายังหน้าหลัก
   > * ผู้ใช้กดปุ่มโปรไฟล์เพื่อเปิดเข้าไปยังหน้าโปรไฟล์หลักของตนเอง
   > * ผู้ใช้กดปุ่มแก้ไขโปรไฟล์เพื่อเปิดหน้าแก้ไขโปรไฟล์และแก้ไขข้อมูลที่ตนต้องการลงไป
   > * เมื่อใส่ข้อมูลเสร็จสิ้นผู้ใช้ทำการกดปุ่มยืนยันและกลับมาที่หน้าโปรไฟล์พร้อมกับข้อมูลที่แก้ไขเสร็จสิ้น
* ### UI flow
    ### Home Page
   ![ui flow](https://www.img.in.th/images/fbdc8860b6fc58a37befa97de1765c64.png)
   ### Profile Page
   ![ui flow](https://www.img.in.th/images/93402e12326b454f1db72b438dd44366.png)
   ### Edit Profile Page
   ![Edit](https://www.img.in.th/images/f7e5460c5ab6e769db3484e74771b193.png)

* ### Acceptance test
   | case no | case name | case description |input : username(length = 20 , English Only) |input : password (Upper, lower, special) lenght >= 8 |input : picture(optional)|input : sex (male , female , lgbtq+, -, optional)|input : weigth (number, kg, optional)|input : height ( number, cm,optional)|expected result |
   | ---------------- | ------------- | ------------- | ------------------|  ------------- |------------- |------------- |------------- |------------- |------------- |
   | 1  | edit success| edit success|Thanawat|Thanawat_1234|||||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 2  |edit success|edit success|Jinny|Jimmy_245|ใส่รูป|female|59|165|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 3  |edit success|edit success|Sahapol|Saha_45|ใส่รูป|-|63||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 4  |edit success|edit success|Panupong|JanlekLover_666|ใส่รูป|lgbtq+||172|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 5  |edit success|edit success|Nammy|Thanawat_1234|ใส่รูป||56|165|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 6  |edit success|edit success|Eartzh|Immage_Pro34||male|73||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 7  |edit success|edit success|Belle|SP_xsd54|ใส่รูป|-|||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 8  |edit success|edit success|Poom|Poomra_Pee_s5|ใส่รูป||80||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 9  |edit success|edit success|WinTH|XYss_583|ใส่รูป|||175|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 10  |edit success|edit success|ArmNaja|P55_sd_62||lgbtq+|100||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 11  |edit success|edit success|PonTanin|Tan_65XPo||-||160|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 12  |edit success|edit success|RungTy|Sukrit_44137|||100|190|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 13  |edit success|edit success|Lilly|Supres23_|ใส่รูป||||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 14  |edit success|edit success|Lee|henr_d39||male|||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 15  |edit success|edit success|Yuna|Agsd_4|||60||โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 16  |edit success|edit success|Patty|HjKrm_24||||185|โชว์หน้าprofileพร้อมกับสิ่งที่Editมา|
   | 17  |edit fail|username เกิน20ตัวอักษร|ThanawatEarth123456789|Thanawat_5669|||||alert message : More than 20 characters|
   | 18  |edit fail|ไม่ใส่ username และ password|||||||alert message :: please fill password and username|
   | 19  |edit fail|ไม่ใส่ password|Patty||||||alert message :: please fill password|
   | 20  |edit fail|ไม่ใส่ username||HjKrm_24|||||alert message :: please fill username|

* ### Technical
  ### Frontend
  ![ui flow](https://www.img.in.th/images/c2dc898eecf0216d771530a852253ef9.png)
  ### Backend
  ![ui flow](https://www.img.in.th/images/7db16400106d1709ae9ec88eae7921b9.png)