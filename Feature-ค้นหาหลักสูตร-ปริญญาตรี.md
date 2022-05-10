# Flow ค้นหาหลักสูตร ปริญญาตรี

### ขั้นตอนการรันโปรเจค
#### Frontend
```
npm install
npm run serve
```
#### Backend
```
npm install
npm run dev
```

### Topics
* [**User Flow**](#User-Flow)
* [**UI Flow**](#UI-Flow)
* [**Acceptance Test**](#Acceptance-Test)
* [**การทดสอบในแต่ละ level**](#การทดสอบในแต่ละ-level)
* [**Technical**](#Technical)

Project Management Tools สำหรับลิสต์ Task และวางแผน
> https://app.asana.com/0/1202251954327343/list

## User Flow

1. เมื่อผู้ใช้งานเข้าสู่ flow นี้ ผู้ใช้งานจะอยู่ที่หน้า `Search Page`


## UI Flow

<div align='center'><img src='https://github.com/Chaiyawat-Roong/Sw-tool-final/blob/master/image/UI-1.png' width='100%'></img></div><br>


* เมื่อผู้ใช้เข้ามายังหน้า ค้นหา จะพบกับ Dropdown ต่างๆ เพื่อใช้ในการ filter ตามหัวข้อนั้นๆ
* เมื่อใช้ทำการเลือกเมนู Dropdown จะมี card ข้อมูลหลักสูตรขึ้นมาให้ตามที่ผู้ใช้เลือก filter


## Acceptance Test
* เขียนเพื่อวางแผนให้เห็นผลลัพธ์ที่คาดหวัง
> [**https://docs.google.com/spreadsheets/d/1ur5kk0CXAwGg5ruxV1QF6YgqIwgnIxD6RN5Gl9r2mFg/edit?usp=sharing**](https://docs.google.com/spreadsheets/d/1ur5kk0CXAwGg5ruxV1QF6YgqIwgnIxD6RN5Gl9r2mFg/edit?usp=sharing)

## การทดสอบในแต่ละ level
ทดสอบทั้งในฝั่งของ Frontend และ Backend
### Unit Testing
* ใช้ Jest ในการทดสอบ
* ทดสอบแต่ละส่วนเป็นอิสระต่อกัน ว่าส่วนนั้นสามารถทำงานได้ถูกต้องหรือไม่
### Component Testing
* ใช้ Cypress ในการทดสอบ
* ทดสอบการทำงานร่วมกันของแต่ละส่วน
### End to End Testing
* ใช้ Cypress ในการทดสอบ
* ทดสอบทั้ง Flow การทำงานของทั้งระบบ โดยอ้างอิงความสามารถตาม Acceptance Test
## Technical

### Frontend
* UI Design
* Coding - Vue.js
* Testing - Unit Testing & Component Testing
* Deployment - Docker

### Backend
* Coding - Express
* Deployment - Docker

### Database
* MySQL


ใช้ AWS RDS cloud database เพื่อเป็น Cloud Database โดยมี table เบื้องต้นดังนี้
* application - ประกาศรับสมัคร
* faculty - คณะ
* applicationRound - รอบรับสมัคร
* program - โครงการ
* course - หลักสูตร