## การสมัครเป็นช่าง
รายละเอียดขั้นตอนการทำงาน
![](https://camo.githubusercontent.com/9e32c728c554e544a9f7624b5f324a773e1fcf9c/68747470733a2f2f73636f6e74656e742e66626b6b322d382e666e612e666263646e2e6e65742f762f74312e31353735322d392f35303739353438395f3337363534393033333138333030335f343537363239303738393231343132363038305f6e2e6a70673f5f6e635f6361743d313034265f6e635f657569323d41654550574869305f666c7257556b384976592d6c375f5a57336e73586e6967716e4c55766a6d6f4778516d4b75467643675352793558796d78724e5961684f6361393243516d47366e5a7232554e4531714d39744a36564f6e64703444575170547745376542353073416a3177265f6e635f68743d73636f6e74656e742e66626b6b322d382e666e61266f683d6563333131303732613762393930656634366137396237653632303730356539266f653d3543463434333434)

## Detailed Actions
- *Action*: ช่างกด Accept ตอนกรอกข้อมูลเพื่อยืนยันการสมัครเป็นช่าง

Event | Endpoint URL | Service | Database
--- | --- | --- | ---
Register<br>Mechanics | POST<br>`/mechanics/:id/informaition` | Mechanics | MongoDB


Expect output: 
```

[  
   "a5kei8d790fw09bvcoevc":{
      "username":"jameonline",
      "password":"cf23df2207d99a74fbe169e3eba035e633b65d94",
      "garage_name":"Chang James Shop",
      "machanic_name":"Bratt Pitch",
      "coordinate":{  
         "lat":29.001993213,
         "lng":18.09002313
      },
      "price":{  
         "patch_rubber":90,
         "change_rubber":120
      },
      "number_of_customer":20,
      "address":"Khaosan Road, Bangkok",
      "join_date":"12/1/2019",
      "contact":{  
         "tel":"099-9999999",
         "line":"rubber01"
      },
      "status":"0"
   },
   "a5kei8d790fw09sdfsdf":{  
      "username":"koonnatei",
      "password":"cd33df2207d99a74fbe169e22ba035e633b65dow",
      "garage_name":"Koon Shop",
      "machanic_name":"Puncha Puns",
      "coordinate":{  
        "lat":29.77993213,
         "lng":12.09002313
      },
     "price":{  
         "patch_rubber":30,
         "change_rubber":320
      },
      "number_of_customer":2,
      "address":"Ladkrabang, Bangkok",
      "join_date":"11/1/2019",
      "contact":{  
         "tel":"099-2199999",
         "line":"pun221"
      },
      "status":"1"
}
]

```

**Action: เลือกช่างที่ต้องการใช้บริการ**

`GET /mechanics/a5kei8d790fw09sdfsdf/information`

เมื่อเข้าหน้าค้นหาช่าง :id จะเท่ากับ "a5kei8d790fw09sdfsdf"

Expect output: 
```
{  
   "garage_name":"Koon Shop",
   "machanic_name":"Puncha Puns",
   "username":"koonnatei",
   "password":"cd33df2207d99a74fbe169e22ba035e633b65dow",
   "coordinate":{  
      "lat":29.77993213,
      "lng":12.09002313
   },
   "price":{  
      "patch_rubber":30,
      "change_rubber":320
   },
   "number_of_customer":2,
   "address":"Ladkrabang, Bangkok",
   "join_date":"11/1/2019",
   "contact":{  
      "tel":"099-2199999",
      "line":"pun221"
   },
   "status":"1"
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
1. เข้าสู่หน้าแรกของเว็บไซต์แล้วกดปุ่ม “สมัครเป็นช่าง”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/01.png?alt=media&token=c8618a53-5fcb-400b-8ca1-18ab9bf3f67e)

2. ระบบจะแสดงหน้าสมัครสมาชิกซึ่งช่างจำเป็นต้องกรอกข้อมูลให้ครบทุกช่อง

3. กดปุ่ม “สมัครสมาชิก”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/31.png?alt=media&token=8135b29d-a247-4bf7-a97a-edd2c7188aa6)

4. หน้าสิ้นสุดการสมัครสมาชิก
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/04.png?alt=media&token=19337219-ef40-4768-8ba7-a74328e4606b)