## 12 Factor
1. Codebase
- ควรจะใช้ Codebase เดียวกัน Repo เดียวกัน หรือหนึ่ง Microservice หนึ่ง Repo และหนึ่ง Codebase ควรที่จะสามารถ Deploy ได้ตั้งแต่ Non-prod ไปจนถึง Prod
2. Dependencies
- ควรระบุ Dependencies ให้ชัดเจนว่าเราจะใช้ Package อะไร version ไหนเพื่อป้องกันความผิดพลาดไปในตัว
3. Config
- ควรเก็บค่า config แยกไว้ในแต่ละ Environment
4. Backing services
- อะไรก็ตามที่เราไปเรียกใช้ เช่น datastore, queue, smtp หรือ caching ต่าง ๆ ก็ตามจะต้องสามารถนำมาเสียบแทนที่ได้ โดยที่ระบบของเรายังคงต้องรันได้ และ ต้องไม่มีการแก้ไข Code ใด ๆ
5. Build, Release and Run
- ในส่วนนี้ได้แบ่งออกเป็น 3 หัวข้อย่อยในการ Deploy ออกมา

    > Build state: ส่วนนี้จะเป็นส่วนของการ build โปรแกรมที่เราได้เขียนออกมาจาก Source code ที่เราได้ทำการ Commit ขึ้นมา นำมาทำการ Deployment

    > Release stage: ขั้นตอนการ Release จะสร้างขึ้นกับจากการ Build stage และ รวมเข้ากันกับตัว config ตาม Environment ของเรา

    > Run stage: เป็นส่วนของ Runtime ซึ่งจะเรียกใช้ Application ที่เราทำการ Release ใน Environment และ Version ที่เรากำหนด
6. Process
- ทำงานแบบ Stateless Process ไม่ควรเก็บข้อมูลต่าง ๆ เช่น เก็บ Session เอาไว้ที่ Server ที่ User เข้ามาเนื่องจากการเข้ามาของ User ในครั้งต่อ ๆ ไปอาจจะไม่ได้เข้ามาที่เครื่องเดิมก็ได้ ดังนั้นเมื่อมีความจำเป็นจะต้องการเก็บข้อมูลใด ๆ ก็ควรที่จะเก็บเอาไว้ใน Backing service แทน
7. Port binding
- การแสดงผลของแอปพลิเคชันสู่ภายนอก ควรมีการเรียกใช้ Dependencies เฉพาะเจาะจง
8. Concurrency
- สามารถปรับ Scale ได้ 
9. Disposability
- ควรที่จะ Fast startup และเมื่อมีความต้องการที่จะ Stop service ก็ควรที่จะทำ Graceful shutdown 
10. Dev/prod parity
- Environment ที่ใช้ควรให้มีความใกล้เคียงกันมากที่สุด
11. Logs
- Log ควรจัดการให้เป็นลำดับเวลาและอยู่ในรูปของตัวอักษร
12. Admin process
- ควรแยกพวก Admin tools หรือ Server ต่าง ๆ แต่ถ้ามีอะไรที่มันจำเป็นต้องใช้ร่วมกัน ก็ใช้ได้ แต่เมื่อใช้เสร็จก็ควรที่จะแยก หรือลบทิ้งไป

## 12 Factor with Docker
1. Codebase
- กำหนด Git Versioning

 ![port](https://imgz.io/images/2022/04/17/unknown.png)

2. Dependencies
- ประกาศ Dependencies ใน package.json
3. Config
- กำหนด Config ต่างๆใน environment
4. External services
- การบริการภายนอกที่แอปพลิเคชันใช้คือฐานข้อมูล
5. Build, Release and Run
- เฟส build release run จะต้องแยกจากกันโดยจะใช้ pipeline ของ docker ในการพัฒนาทั้งหมด
6. Process
- ควรเก็บเฉพาะข้อมูลที่จำเป็นเท่านั้น
7. Port binding
- กำหนด port ที่ต้องการจะ map

 ![port](https://imgz.io/images/2022/04/17/unknown.png)

8. Concurrency
- มี Process Model แบบเดียวคือ Http Server
9. Disposability
- ควรใช้ image ที่สามารถรวมเข้ากับไฟล์ Docker-compose ของแอพพลิเคชั่นได้อย่างง่ายดาย 
10. Dev/prod parity
- environment ควรให้มีความใกล้เคียงกันมากที่สุด
11. Logs
- ควรจัดการให้เป็นลำดับเวลาและอยู่ในรูปของตัวอักษร
12. Admin process
- ควรแยกพวก Admin tools หรือ Server ต่าง ๆ แต่ถ้ามีอะไรที่มันจำเป็นต้องใช้ร่วมกัน ก็ใช้ได้ แต่เมื่อใช้เสร็จก็ควรที่จะแยก หรือลบทิ้งไป