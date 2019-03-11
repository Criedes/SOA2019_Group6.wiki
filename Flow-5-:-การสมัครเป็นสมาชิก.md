## การสมัครเป็นสมาชิก
รายละเอียดขั้นตอนการทำงาน
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/Slide1.PNG?alt=media&token=25eda8aa-e66e-4500-b614-0f0a48af8944)

## Detailed Actions
- *Action*: ช่างกด "สมัครสมาชิก" ตอนกรอกข้อมูลเพื่อยืนยันการสมัครเป็นสมาชิก

Event | Endpoint URL | Service | Database
--- | --- | --- | ---
Post all data<br>customer | POST<br>`/customer/register` | Customer Information | MongoDB

Expect output: OK
```
{ 
    "status" : "Registered"
}
```
Expect output: Error response
```
{
    "status" : "Error"
}
```

### ข้อดี - ข้อเสียที่เลือกใช้ Database แบบ NoSQL
**ข้อดี**
1. เนื่องจากเว็บเราต้องการเน้นเรื่องความรวดเร็วในการใช้งานเป็นหลักเลยเลือกใช้ดาต้าเบสแบบ NoSQL เพื่อเข้ามาช่วยให้การ Read/Write ข้อมูลทำได้เร็วมากขึ้น
2. หากในอนาคตได้นำไปใช้งานจริงตัว NoSQL จะสเกลงานได้ใหญ่กว่าฐานข้อมูลแบบ SQL ค่อนข้างมาก

**ข้อเสีย**
1. หากในอนาคตตัวเว็บมีการเก็บข้อมูลต่าง ๆ มากขึ้น ความสัมพันธ์ของข้อมูลมากขึ้นจะทำให้ความซับซ้อนของการเก็บข้อมูลมากขึ้นตามไปด้วย
2. การออกแบบ Database ทำได้ยาก หากไม่สื่อสารกับคนทีมดี ๆ อาจจะมีปัญหาเรื่องการใช้งานในภายหลัง

***

## Flow การทำงาน

1. เข้าสู่หน้าแรกของเว็บไซต์แล้วกดปุ่ม “สมัครสมาชิก”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/5.1.png?alt=media&token=c9ac89a7-d73d-4cf2-a3bc-987346ce5732)

2. ระบบจะแสดงหน้าสมัครสมาชิกซึ่งผู้ใช้จำเป็นต้องกรอกข้อมูลให้ครบทุกช่อง
3. กดปุ่ม “สมัครสมาชิก”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/5.2-3.png?alt=media&token=34e6f24d-db83-4884-9330-24f5b1d20315)

4. หน้าสิ้นสุดการสมัครสมาชิก
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/04.png?alt=media&token=19337219-ef40-4768-8ba7-a74328e4606b)