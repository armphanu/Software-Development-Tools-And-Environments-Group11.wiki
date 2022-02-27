## Front-end
> ใช้ cypress ในการเทส
  1. ### Unit test
    ทำการเทสหน้า editProfile เทสการเพิ่ม/ลบ tag ว่าจะสามารถทำงานได้ตามที่ต้องการหรือไม่
   

  2. ### Component test  
    ทำการเทสหน้า editProfile โดยการmockup apiขึ้นมาว่าสามารถแสดงtagของผู้ใช้ได้ถูกต้องตามที่ต้องการหรือไม่ 
    ทำการmock apiโดยใช้ cy.intercept()สำหรับใช้ในการเทส
   ![](https://cdn.discordapp.com/attachments/942379736447991810/947528448757362708/unknown.png)

   *ตัวอย่างการmock-api*
## Back-end
> ใช้ jest ในการเทส
  1. ### Component test
    ทำการเทสหน้า api ที่ทำการmatch userและ postที่ความสนใจใกล้เคียงuser โดยทำการmock dbขึ้นมา
   ![](https://cdn.discordapp.com/attachments/942379736447991810/947528578034192464/unknown.png)

   *ตัวอย่างการmock-db*
##  End-to-end test 
> ใช้ cypress ในการเทส

ทำการเทสระบบโดยรวมที่เกี่ยวกับfeature matching post หลักๆคือการเพิ่มtagและบันทึก tagโดยtagที่ทำการเพิ่มไปเมื่อกลับเข้าไปแก้ไขต้องปรากฎขึ้นมา
และเมื่อกลับไปยังหน้าหลักต้องมีโพสและ userที่tagใกล้เคียงกับที่เราเลือกไป

