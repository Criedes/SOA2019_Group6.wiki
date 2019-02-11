# ตอบรับการร้องขอบริการ
รายละเอียดขั้นตอนการทำงาน
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/rrr.jpg?alt=media&token=5106caeb-aafc-44b4-8307-76de68b1272a)

**Action: ช่างกด Accept เมื่อมีลูกค้าเรียกใช้บริการ**

| Event                    | End Point                                         | Service   | Database |
|--------------------------|---------------------------------------------------|-----------|----------|
| Get Customer Position  | `GET /customerinfo/:id/position`<br>`:id = mechanic no.`| Customer Information | MongoDB  |
| Get Customer information| `GET /customerinfo/:id`<br>`:id = mechanic no.`| Customer Information | MongoDB  |
| Post Position Mechanic| `Post /mechanics/:id/position`<br>`:id = mechanic no.`| Mechanics | MongoDB  |
| Update state| `Update /mechanics/:id/state`<br>`:id = mechanic no.`| Mechanics | MongoDB  |

**Action: ช่างกด Finish เมื่อบริการเสร็จสิ้น**

| Event                    | End Point                                         | Service   | Database |
|--------------------------|---------------------------------------------------|-----------|----------|
| Update count customer| `Update /mechanics/:id/information/count`<br>`:id = mechanic no.`| Mechanics | MongoDB  |
| Update state| `Update /mechanics/:id/state`<br>`:id = mechanic no.`| Mechanics | MongoDB  |


### ข้อดี - ข้อเสียที่เลือกใช้ Database แบบ NoSQL
**ข้อดี**
1. เนื่องจากเว็บเราต้องการเน้นเรื่องความรวดเร็วในการใช้งานเป็นหลักเลยเลือกใช้ดาต้าเบสแบบ NoSQL เพื่อเข้ามาช่วยให้การ Read/Write ข้อมูลทำได้เร็วมากขึ้น
2. หากในอนาคตได้นำไปใช้งานจริงตัว NoSQL จะสเกลงานได้ใหญ่กว่าฐานข้อมูลแบบ SQL ค่อนข้างมาก

**ข้อเสีย**
1. หากในอนาคตตัวเว็บมีการเก็บข้อมูลต่าง ๆ มากขึ้น ความสัมพันธ์ของข้อมูลมากขึ้นจะทำให้ความซับซ้อนของการเก็บข้อมูลมากขึ้นตามไปด้วย
2. การออกแบบ Database ทำได้ยาก หากไม่สื่อสารกับคนทีมดี ๆ อาจจะมีปัญหาเรื่องการใช้งานในภายหลัง

***


### Flow การทำงาน
1. เมื่อมีลูกค้าติดต่อขอใช้บริการให้กดปุ่ม “Accept”
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/00001.png?alt=media&token=e4610a91-b2dd-4a3c-975c-26d7800ec757)

2. คุยแชทกับลูกค้า

3. เดินทางตาม Google Map ไปยังจุดที่ลูกค้าอยู่

4. กดปุ่ม “ดำเนินการเสร็จเรียบร้อย” เมื่อซ่อมเสร็จ
![](https://firebasestorage.googleapis.com/v0/b/checkin-class-itkmitl.appspot.com/o/00002.png?alt=media&token=280da679-700b-423e-b5f7-81291a1057a6)

