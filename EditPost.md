# Flow: EDIT POST
* ### User flow
   ![User flow](https://www.img.in.th/images/36bc949339adbc2d931d49e2c7dfd6e5.png)

* ### UI flow
   ![ui flow](https://www.img.in.th/images/5b6c5adb5f321e7a8c2ceae5b018fafa.png)

* ### Acceptance test
   | case no | case name | case description | input : title (0 < length <= 50) | input : description (optional)| input : picture (optional)| expected result |
   | ---------------- | ------------- | ------------- | ------------------ | ------------- | ------------- |  ------------- |
   | 1  | edit success  | edit success|อยากลดน้ำหนักทำยังไงดี|||edit post show on home page|
   | 2  | edit success  | edit success|อยากลดน้ำหนักภายใน 30 วัน|ขอข้อมูลดีๆด้วยครับ||edit post show on home page|
   | 3  | edit success  | edit success|อยากลดน้ำหนักง่ายๆภายใน 10 วัน||https://familydoctor.org/wp-content/uploads/2016/11/exercise-705x370.jpg|edit post show on home page|
   | 4  | edit success  |edit success|อยากลดน้ำหนักง่ายๆภายใน 10 วัน|ขอข้อมูลที่ใช้งานได้จริงด้วยครับ|https://domf5oio6qrcr.cloudfront.net/medialibrary/2293/l0908b16207233934035.jpg|edit post show on home page|
   | 5  | edit fail  |ไม่ใส่title||อยากลดความอ้วนภาบใน1วันครับพี่ๆ||error massage :: please fill the  title|
   | 6  | edit fail  |ใส่title เกิน 50 ตัวอักษร|อยากลดน้ำหนักง่ายๆภายใน 10 วันอยากลองใช้ท่าทางอื่นๆในการออกกำลังกายด้วยครับ|||alert message : More than 50 characters|
   | 7  | edit fail  |พิมพ์ spacebar ที่ title อย่างเดียว|" "|วิธีออกกำลังกาย||alert message: Please fill the title|
   | 8  | delete success  |กดปุ่ม ลบโพส||||post gone|
   | 9  | delete fail  |cannot delete post||||post not delete|


