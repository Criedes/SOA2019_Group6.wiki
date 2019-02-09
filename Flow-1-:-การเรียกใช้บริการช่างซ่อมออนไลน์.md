## การเรียกใช้บริการช่างซ่อม
รายละเอียดขั้นตอนการทำงาน
![](https://drive.google.com/uc?authuser=0&id=1QNW8_NUFZiwOSKw_296MR8IP6q5SIcGk&export=download)

Flow การทำงาน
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
| Post Customer information | `POST` `/customerinfo`| Customer Information | MongoDB  |
| Get Mechanic postion | `GET` `/mechanic/:id/position` `:id = mechanic no.`| Mechanics | MongoDB  |

