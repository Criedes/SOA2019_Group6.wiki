## การเรียกใช้บริการช่างซ่อม
รายละเอียดขั้นตอนการทำงาน
![](https://www.img.in.th/images/e03e4b2901da76c2254abe1ba02ce7e8.png)

# Action
***

**Action: ไปที่หน้าค้นหาช่าง**

| Event                     | End Point                                   | Service   | Database |  
|---------------------------|---------------------------------------------|-----------|----------|
| Get Mechanics Information | `GET` `/mechanics/:id/information` `:id = all` | Mechanics | MongoDB  |   


**Action: เลือกช่างที่ต้องการใช้บริการ**

| Event                    | End Point                                         | Service   | Database |
|--------------------------|---------------------------------------------------|-----------|----------|
| Get Mechanic Information | `GET` `/mechanics/:id/information` `:id = mechanic no.` | Mechanics | MongoDB  |

**Action: เรียกใช้ช่าง**

| Event                    | End Point                                         | Service   | Database |
|--------------------------|---------------------------------------------------|-----------|----------|
| Get Mechanic position | `GET` `/mechanics/:id/position` `:id = mechanic no.`| Mechanics | MongoDB  |

# Input and Output
***

**Action: ไปที่หน้าค้นหาช่าง**

`GET /mechanics/:id/information`

เมื่อเข้าหน้าค้นหาช่าง :id จะเท่ากับ all
**GET /mechanics/:id/information**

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

### Flow การทำงาน
1. เข้าสู่หน้าแรกของเว็บไซต์โดยหากต้องการเรียกใช้บริการจากช่างให้กดเลือกเมนูค้นหาช่างจาก Menu bar หรือด้านซ้ายของ banner ก็ได้เช่นกัน
![](https://ndos.pro/uploads/142/4109/opynntbb3ihhrpzw.png)

2. เข้าสู่หน้าเลือกช่างโดยเว็บไซต์จะแสดงรายละเอียดของช่างและตำแหน่งของช่าง
![](https://ndos.pro/uploads/142/4112/3ouoan6lpjxwv3d3.png)

3. เมื่อเลือกช่างจะแสดง Modal ขึ้นมาแสดงโดยให้ผู้ใช้งานสามารถดูข้อมูลเพิ่มเติมและกดเรียกใช้บริการ
![](https://ndos.pro/uploads/142/4113/yalkowdbaivomtzm.png)

4. เมื่อเลือกช่างได้แล้วจะแสดงหน้าแชทและตำแหน่งของช่างขณะช่างกำลังเดินทางมาหาผู้ใช้งาน
![](https://ndos.pro/uploads/142/4111/h93tmxb989r7ywfe.png)

5. หน้าสิ้นสุดการให้บริการ
![](https://ndos.pro/uploads/142/4108/sc19cfl0a9ulbohx.png)

