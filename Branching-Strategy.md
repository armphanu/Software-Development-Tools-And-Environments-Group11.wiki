# Branching Strategy
## เทคนิคที่เลือกใช้  : Feature Branch Strategy
     คือ เป็นการให้ developer สร้างกิ่งแยกของแต่ละ feature ออกมาได้

   **เลือกใช้เพราะ**
- 


![Feature Branch](https://cdn.discordapp.com/attachments/933351742496710728/936985776208642168/155993572204-gitflow.webp)

### การทำงาน
 - กิ่ง master เปรียบเสมือน งานที่เสร็จสมบูรณ์แล้วพร้อมที่จะ deploy
 - กิ่ง develop คือ กิ่งที่เอาไว้ให้ develop พัฒนาโปรแกรม เพื่อทดสอบ โปรแกรม ก่อนที่จะเอาไปรวมกับกิ่ง master
 - กิ่ง feature คือ กิ่งที่เอาไว้ให้ สำหรับพัฒนา feature ต่างๆ เช่น create post, edit post, commend/like/report ก็จะมี กิ่ง feature 3 กิ่งแยกกัน และเมื่อพัฒนา feature ไหนทำเสร็จแล้วก็จะ merge รวมกับกิ่ง develop โดยการยิง pull request และเมื่อทำการ merge เสร็จแล้วก็ต้องทำการลบกิ่ง featrue นั้น



