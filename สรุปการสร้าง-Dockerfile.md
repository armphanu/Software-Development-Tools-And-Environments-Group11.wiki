# Frontend
## จะมี 2 ส่วนการทำงานได้แก่
### 1. ส่วนในการ build vue project เริ่มจาก
เลือกใช้ docker image node version 16-alpine3.14
```1
FROM node:16-alpine3.14 AS build
```
กำหนด work directory path เป็น /app
```2
WORKDIR /app
```
copy file package.json ไปยัง work directory
```3
COPY package.json ./
```
ทำการติดตั้งNode module ด้วยคำสั่ง npm install
```4
RUN npm install
```
copy file ทั้งหมดไปยัง work directory
```5
COPY . .
```
ทำการ build vue ด้วยคำสั่ง npm run build
```6
RUN npm run build
```
### 2. create nginx server
เลือกใช้ docker image nginxmversion :1.21.6-alpine
```1
FROM nginx:1.21.6-alpine AS prod-stage
```
copy folder dist จาก work directory /add/dist ไปยัง /usr/share/nginx/html เพื่อให้ nginx นำไฟล์ html ของโปรเจ็คที่buildไปใช้
```2
COPY --from=build /app/dist /usr/share/nginx/html
```
# Backend
เลือกใช้ docker image node version 16-alpine3.14
```1
FROM node:16-alpine3.14 
```
กำหนด work directory path เป็น /app
```2
WORKDIR /app
```
copy file package.json ไปยัง work directory
```3
COPY package.json ./
```
ทำการติดตั้งNode module ด้วยคำสั่ง npm install
```4
RUN npm install
```
copy file ทั้งหมดไปยัง work directory 
```5
COPY . .
```
ระบุให้เป็น port 3000
```6
EXPOSE 3000
```
สั่ง node index.js เพื่อเริ่มการทำงาน express web server
```7
CMD [ "node", "index.js" ]
```