## การเข้าสู่ระบบ
รายละเอียดขั้นตอนการทำงาน
![](https://www.img.in.th/images/88fbb32ca946981a6ababec54f8d3c8d.png)

# Action
## Action: รับค่าIDของช่างมา
Event | End Point | Service | Database 
-------- | -------- | -------- | -------- |
Post username,password Mechanic | `POST`  `/mechanics/login` | Login Service | MongoDB |
## Action: กรอกusernameและpasswordและเข้าสู่ระบบ
Event | End Point | Service | Database 
-------- | -------- | -------- | -------- |
Send username and password | `GET`  `/mechanics/:id`  | Login Service | MongoDB |

### ข้อดี - ข้อเสียที่เลือกใช้ Database แบบ NoSQL
**ข้อดี**
1. เนื่องจากเว็บเราต้องการเน้นเรื่องความรวดเร็วในการใช้งานเป็นหลักเลยเลือกใช้ดาต้าเบสแบบ NoSQL เพื่อเข้ามาช่วยให้การ Read/Write ข้อมูลทำได้เร็วมากขึ้น
2. หากในอนาคตได้นำไปใช้งานจริงตัว NoSQL จะสเกลงานได้ใหญ่กว่าฐานข้อมูลแบบ SQL ค่อนข้างมาก

**ข้อเสีย**
1. หากในอนาคตตัวเว็บมีการเก็บข้อมูลต่าง ๆ มากขึ้น ความสัมพันธ์ของข้อมูลมากขึ้นจะทำให้ความซับซ้อนของการเก็บข้อมูลมากขึ้นตามไปด้วย
2. การออกแบบ Database ทำได้ยาก หากไม่สื่อสารกับคนทีมดี ๆ อาจจะมีปัญหาเรื่องการใช้งานในภายหลัง

***


1. เข้าสู่หน้าแรกของเว็บไซต์แล้วกดปุ่ม “หากสมัครแล้วเข้าสู่ระบบ”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/001.png?alt=media&token=5a0cb032-fe76-46a8-a8ca-0262bf27b584)

2. กรอกเบอร์โทรและรหัสผ่าน

3. กดปุ่ม “เข้าสู่ระบบ”

![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/sd.png?alt=media&token=ddba7e94-adac-4bda-add7-5f8ac6a31743)

4. เข้าสู่หน้าโปรไฟล์ช่าง
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/003.png?alt=media&token=681b95ae-84a8-468c-b418-80a35645df14)