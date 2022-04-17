### D01 Secure User Mapping
- เรียกใช้งาน Application ด้วยสิทธิ์อื่นๆ ที่ไม่ใช่ Root เท่านั้น

### D02 Patch Management Strategy
- ควรมีการกำหนด Patch รับมือตามปกติหรือแบบที่ต้องแก้ไขฉุกเฉินไว้ด้วย

### D03 Network Segmentation And Firewalling
- ควรมีการ Design Network โดยกำหนดสิทธิ์ในการเข้าถึงให้ใช้ได้แค่ใน Application ห้ามถูกเรียกจากภายนอก

### D04 Secure Defaults And Hardening
- ตรวจสอบให้ดีว่าไม่มี Component ที่ไม่ได้ใช้อยู่ใน Container และสำหรับตัวที่ใช้ก็ควรมีการ Locked Down ไว้ด้วย

### D05 Maintain Security Contexts
- ควรแยกการทำงานของแต่ละส่วนให้ชัดเจน

### D06 Protect Secrets
- พวก Secret File ควรมีการจัดการและป้องกันให้เหมาะสม

### D07 Resource Protection
- จัดการ Resource ให้อยู่ใน Limit Resource อยู่เสมอจะได้ไม่กระทบต่อการทำงานของ Container ตัวอื่น

### D08 Container Image Integrity And Origin
- บน Container ควรมี OS อยู่เสมอและควรมีการตรวจสอบด้วยว่า Image ที่อยู่ใน Container ไม่ได้ถูกเปลี่ยนแปลงไปจากที่ Build

### D09 Follow Immutable Paradigm
- Image ที่ได้ Build มาควรเป็น Read-Only 

### D10 Logging
- ควรมีการเก็บ Log ในทุก ๆ การกระทำที่เกิดขึ้นบน Container และต้องสามารถ Remote เข้ามาดู Log ตัวนั้นได้เช่นกัน