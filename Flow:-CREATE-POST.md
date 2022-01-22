* ### User flow
   ![User flow](https://www.img.in.th/images/06a77482f65a303aae05fe9ec8942e9a.png)
* ### UI flow
   ![ui flow](https://www.img.in.th/images/d828e4b2e157c07385d2c4b6162a4bc7.png)

* ### Acceptance test
   | case no | case name | case description |`            input : title (0 < length <= 50)              ` | input : description (optional)| input : picture (optional)| expected result |
   | ---------------- | ------------- | ------------- | ------------------| ------------- | ------------- |  ------------- |
   | 1  | create success  | create success|วิธีออกกำลังกายแบบง่าย|ขอวิธีออกกำลังกายแบบง่าย||โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 2  | create success  | create success|วิธีออกกำลังกายแบบง่าย||https://png.pngtree.com/element_our/20190603/ourlarge/pngtree-doing-exercise-cartoon-illustration-image_1427879.jpg|โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 3  | create success  | create success|วิธีการลดน้ำหนัก|||โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 4  | create success  |create success|วิธีการรักษาสุขภาพ|อยากมีสุขภาพที่ดีตลอดทั้งปี|https://www.engdict.com/data/dict/media/images_public/exerc-00022095_normal.png|โชว์หน้าHomepage และโชว์โพสที่พึ่งสร้าง|
   | 5  | create fail  |ไม่ใส่title||อยากลดความอ้วนภาบใน1วันครับพี่ๆ||alert message : Please fill the title|
   | 6  | create fail  |ใส่title เกิน 50 ตัวอักษร|อยากถามกำลังใจจากเพื่อนๆที่เพิ่งเริ่มออกกำลังกายหน่อยค่ะ ออกกำลังกายเพื่ออะไรกันบ้างคะ|||alert message : More than 50 characters|
   | 7  | create fail  |พิมพ์ spacebar ที่ title อย่างเดียว|" "|วิธีออกกำลังกาย||alert message: Please fill the title|
  

