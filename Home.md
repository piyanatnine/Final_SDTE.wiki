# [Feature] Search Admission by Dropdown

## User Flow
ผู้ใช้งานระบบทำการเลือกข้อมูลต่างๆของแผนการศึกษาที่ต้องการแล้วระบบจะทำการ query แผนการศึกษาตามข้อมูลข้างต้นมาแสดงผล ดังนี้
![image](https://user-images.githubusercontent.com/56292153/167576229-b350c7bd-dd16-4c6a-bca0-2c9cf2989878.png)

## API 

**getDataSelection :สำหรับเรียกข้อมูลมาใส่ใน drop down ให้ผู้ใช้เลือก**
- endpoint: ```/getSelection```
- request: GET
- Response Type: JSON
- Sample response
  ```
     [{
      "faculity": [],
      "round": [],
      "project": [],
      "course": []
     }]
  ```

**getResult :สำหรับเรียกข้อมูลแผนการศึกษาทั้งหมด**
- endpoint: ``` /getResult ```
- request: GET
- Response Type: JSON
- Sample response
  ```
     [{
    "name": "",
    "tag": {
        "faculity": [],
        "round": [],
        "project": [],
        "course": []
    },
    "description": "",
    "date": "",
    "term": "1/2022"
    }]
  ```
## Database

```
เลือกใช้ database แบบ Nosql
สำหรับ Feature นี้มี Collection ที่เกี่ยวข้องทั้งหมด 2 Collection ดังนี้
```
### Collection Name -> selections
* เก็บข้อมูลตัวเลือกต่างๆของเเต่ละแผนการศึกษา

- Schema
```
{
    faculity: Array,
    round: Array,
    projects: Array,
    course: Array
}
```

### Collection Name -> results
* เก็บข้อมูลแผนการศึกษา

- Schema
```
{
    name: String,
    tag: {
      faculity: String,
      round: String,
      projects: String,
      course: String,
    },
    description: String,
    date: String,
    term: String
}
```

## Task Planning

### Use Trllo for Task management
Click here: https://trello.com/invite/b/4EfW9dqa/0a082dd50842a4f12798726edccabb01/finalsdte

## Acceptence Test

| Case No. | Case No.              |             Case Description             | Steps | Input                      | Expected result                               | Actual result                                                |
|----------|-----------------------|:----------------------------------------:|-------|----------------------------|-----------------------------------------------|--------------------------------------------------------------|
| 1        | ใส่คำค้นหา Success      | ใส่คำค้นหาซึ่งใกล้เคียงกับชื่อคณะ/ หลักสูตร         |    <ul><li>กรอกคำค้นหาในช่อง “คำค้นหาเพิ่มเติม”</li><li>กด Enter</li></ul>   | "Engineer"                 | แสดงผลลัพธ์ที่มีคำค้นหาที่ได้กรอกไปอยู่ในชื่อคณะ/ ชื่อหลักสูตร | แสดงผลลัพธ์ที่มีชื่อคณะ/ หลักสูตรตามที่ได้คาดหวังไว้                       |
| 2        | ใส่คำค้นหา Fail         | ใส่คำค้นหาซึ่งไม่ใกล้เคียงกับชื่อคณะ/ หลักสูตรใดๆเลย |   <ul><li>กรอกคำค้นหาในช่อง “คำค้นหาเพิ่มเติม”</li><li>กด Enter</li></ul>     | "g82vw0"                   | แสดงว่าผลลัพธ์จากการค้นหาเป็น 0                    | แสดงผลลัพธ์จากการค้นหาว่าเป็น 0                                   |
| 3        | เลือกหลายตัวเลือก Sucess | เลือกตัวเลือกหลายๆตัวเลือกพร้อมกัน              |    <ul><li>กดเลือกตัวเลือกที่มีให้อย่างน้อย 2 ตัวเลือกจากหัวข้อใดหัวข้อหนึ่ง</li></ul>    | "วิศวกรรมศาสตร์" "บริหารธุรกิจ" | แสดงผลลัพธ์ที่ตรงกับตัวเลือกใดตัวเลือกนึง           | ผลลัพธ์ที่แสดงทั้งหมดนั้น จะมีเงื่อนไขตรงกับตัวเลือกใดตัวเลือกนึงที่เราได้เลือกไว้ | 

