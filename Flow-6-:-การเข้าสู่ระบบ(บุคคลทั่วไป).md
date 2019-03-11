## การเข้าสู่ระบบ
รายละเอียดขั้นตอนการทำงาน
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/Slide2.PNG?alt=media&token=0d32c68e-3519-42f5-b624-43ce4d44d73b)

# Action
## Action: กรอกusernameและpassword แล้วกดเข้าสู่ระบบ
Event | End Point | Service | Database 
-------- | -------- | -------- | -------- |
Post username,password Customer | `POST`  `/customer /login` | Login Service | MongoDB |
## Action: ดึงข้อมูลสมาชิกมาแสดงหน้าโปรไฟล์
Event | End Point | Service | Database 
-------- | -------- | -------- | -------- |
Get Customer Information | `GET`  `/customer/:id`  | Customer Information | MongoDB |

# Input and Output
***

**Action: กรอกusernameและpassword แล้วกดเข้าสู่ระบบ**

`POST`  `/customer/login`

Expect output: OK
```
{ 
    "status" : "Login_Succeed"
}
```
Expect output: Error response
```
{ 
    "status" : "Login_Error"
}
```

**Action: ดึงข้อมูลสมาชิกมาแสดงหน้าโปรไฟล์**

`GET /customer/:id/information`

ตัวอย่าง GET /customer/3tt04d75a4ad474c9b4b77bfcd743rty /information

Expect output: 
```

[  
   "3tt04d75a4ad474c9b4b77bfcd743rty ":{
   "name": "Alice Meliodas",
    "username": "alicez",
    "password": "er63df2207d99a74fbe169e22ba035e633b67iop"
    "phone_number": "069-6969696"
   }
]

```

### ข้อดี - ข้อเสียที่เลือกใช้ Database แบบ NoSQL
**ข้อดี**
1. เนื่องจากเว็บเราต้องการเน้นเรื่องความรวดเร็วในการใช้งานเป็นหลักเลยเลือกใช้ดาต้าเบสแบบ NoSQL เพื่อเข้ามาช่วยให้การ Read/Write ข้อมูลทำได้เร็วมากขึ้น
2. หากในอนาคตได้นำไปใช้งานจริงตัว NoSQL จะสเกลงานได้ใหญ่กว่าฐานข้อมูลแบบ SQL ค่อนข้างมาก

**ข้อเสีย**
1. หากในอนาคตตัวเว็บมีการเก็บข้อมูลต่าง ๆ มากขึ้น ความสัมพันธ์ของข้อมูลมากขึ้นจะทำให้ความซับซ้อนของการเก็บข้อมูลมากขึ้นตามไปด้วย
2. การออกแบบ Database ทำได้ยาก หากไม่สื่อสารกับคนทีมดี ๆ อาจจะมีปัญหาเรื่องการใช้งานในภายหลัง

***


1. เข้าสู่หน้าแรกของเว็บไซต์แล้วกดปุ่ม “เข้าสู่ระบบ” ด้านของผู้ใช้ทั่วไป
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/6.1.png?alt=media&token=e51e9a25-b3d5-48a3-8faf-42be352ba9fa)

2. กรอกเบอร์โทรและรหัสผ่าน
3. กดปุ่ม “เข้าสู่ระบบ”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/6.2-3.png?alt=media&token=55066496-a6ef-4693-98dd-92976a221df8)

4. เข้าสู่หน้าโปรไฟล์สมาชิก
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/pro.png?alt=media&token=8f7deea1-4716-43c0-bf4c-b5e3ca41f542)
