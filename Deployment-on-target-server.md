### Heroku
![Heroku](https://upload.wikimedia.org/wikipedia/commons/e/ec/Heroku_logo.svg)

>Heroku คือ Platform as a Service (Paas) ที่ Based-on ระบบ Managed Container System คล้ายกับ Docker เป็นแกนกลาง เรียกว่า Dyno 
รายล้อมด้วย Data Service ที่หลากหลาย และบริการอื่น ๆ อีกมากมาย ที่ใช้ในการให้บริการ App สมัยใหม่

- เหตุผลที่เลือก Heroku

    1. การปรับใช้ได้รับการดูแล (อัตโนมัติผ่าน GitHub หรือคู่มือผ่านคำสั่ง git หรือ CLI)

    2. เริ่มต้นได้ทันทีไม่ต้องปรับแต่งมาก
    
    3. รองรับได้หลายภาษา
### ขั้นตอนการ deploy
     ก่อน deploy ให้
     - npm install 
     - npm run build
  1. login เว็ป heroku.com
  2. ทำการสร้าง app ใหม่ขึ้นมา
  3. deploy โดยใช้ Heroku CLI 
  > 
     
     3.1 $ heroku login
     Clone the repository
     3.2 $ heroku git:clone -a <project-name>
         $ cd <project-name>
     Deploy your changes
     3.3 $ git add .
         $ git commit -am "make it better"
         $ git push heroku master
  4. รอจนกว่าระบบจะ build เสร็จการdeployก็จะเสร็จสิ้น