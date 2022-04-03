กลุ่มเรานำ Dockerfile instructions ที่แนะนำมาใช้2ข้อได้แก่
1. FROM เลือกใช้ version image เป็น alpine image ตาม best practices ทั้งหมดเพราะ มีการควบคุมที่แน่นหนาและมีขนาดเล็ก
  >   
      FROM node:16-alpine3.14 AS build
      FROM nginx:1.21.6-alpine 

   
2. WORKDIR สร้างpathขึ้นเพื่อให้ง่ายต่อการจัดการและทำงาน
  >   
      WORKDIR /app
      สร้าง directory ไว้เพื่อให้นำไปใช้ต่อได้ง่ายเช่นเราสร้าง workdir ไว้ตอน build vue project
      เมื่อต้องการนำไปใช้ต่อตอนที่จะใช้ nginx server ก็copy directoryมาใช้เช่น
      COPY --from=build /app/dist /usr/share/nginx/html
      ทำการ copy app/dist มาใช้สำหรับ run nginx server