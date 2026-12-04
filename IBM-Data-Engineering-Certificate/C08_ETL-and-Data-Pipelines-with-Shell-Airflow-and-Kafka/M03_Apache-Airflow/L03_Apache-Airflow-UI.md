# Apache Airflow UI

`Tags: Airflow, DAG, UI, monitoring, task-instance`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M03 Apache Airflow                        |
| **Lesson**        | L03 Apache Airflow UI                     |
| **Date studied**  | 2026-12-03                                |

---

## Table of Contents

- [Overview](#overview)
- [DAGs View](#dags-view)
- [Grid View](#grid-view)
- [Graph View](#graph-view)
- [Task Instance Context Menu](#task-instance-context-menu)
- [Code View](#code-view)
- [Task Duration View](#task-duration-view)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้พาดู Apache Airflow UI ซึ่งช่วยให้ทำงานกับ data pipeline ได้ง่ายขึ้น ตั้งแต่การสำรวจว่ามี DAG อะไรบ้างใน environment ไปจนถึงการเจาะลงไปดูโค้ดและการรันของแต่ละ task ความรู้นี้สำคัญต่อการ monitor และตรวจสอบปัญหาของ pipeline

```mermaid
flowchart TD
    A[DAGs View] -->|select DAG name| B[Grid View]
    B --> C[Graph View]
    B --> D[Code View]
    B --> E[Task Duration View]
    B -->|click task| F[Task Instance Context Menu]
    C -->|click task| F
```

---

## DAGs View

หน้าแรกของ Airflow UI เปิดมาที่ **DAGs view** โดย default เป็นตารางที่แต่ละแถวแสดงข้อมูลแบบ interactive ของ DAG หนึ่งตัว

| ข้อมูลในแต่ละแถว | รายละเอียด |
| --- | --- |
| Pause toggle | อยู่คอลัมน์ด้านหน้า ใช้ pause หรือ unpause DAG |
| DAG name | ชื่อ DAG คลิกเพื่อดูรายละเอียด |
| Owner | เจ้าของ DAG ในตัวอย่างเป็น Airflow ซึ่งบอกว่าเป็นตัวอย่างที่ built-in มากับ Airflow |
| Recent task status | สถานะของ task ใน DAG run ปัจจุบันหรือล่าสุด |
| Schedule | รอบการรัน ในตัวอย่างแสดงในรูปแบบ crontab |
| Previous DAG runs | สถานะของ DAG run ก่อนหน้าทั้งหมด |
| Last run | วันและเวลาที่รันล่าสุด |
| Next run | วันและเวลาของรอบถัดไปตาม schedule |
| Quick links | ทางลัดไปยังข้อมูลเชิงลึกของ DAG |

ในตัวอย่าง มีเพียง `example_bash_operator` ที่กำลังรัน ส่วน DAG อื่นถูก pause ไว้ทั้งหมด

---

## Grid View

การ visualize DAG เริ่มจากคลิกชื่อ DAG ใน DAGs view ตัวอย่างในวิดีโอคือ DAG ชื่อ `simple-example` ซึ่งปุ่ม toggle เปิดอยู่ โดยผู้สอนอธิบายว่า DAG กำลังรันอยู่ใน production environment

เมื่อเลือกแล้วจะเปิด **grid view** ซึ่งแสดง timeline สถานะของ DAG และ task ในแต่ละ run

- เลือก **base date** และจำนวน run ที่ต้องการแสดงได้
- สถานะแต่ละแบบมีสีตาม legend บนหน้าจอ
- hover เมาส์บน task ใน timeline เพื่อดูข้อมูลเพิ่มเติม

---

## Graph View

คลิก **Graph** เพื่อดู task และ dependency ของ DAG ตัวอย่างเป็น multi-operator DAG คือ DAG ที่ใช้ operator มากกว่าหนึ่งชนิด โดย `execute_function` ต้องรอให้ `print_hello` รันก่อน

```mermaid
flowchart LR
    A["print_hello (BashOperator)"] --> B["execute_function (PythonOperator)"]
```

- สีของ task แยกตามชนิดของ **operator**
- กดสลับปุ่มสถานะ (status) เพื่อ filter มุมมองได้

---

## Task Instance Context Menu

เปิดได้ทั้งจาก grid view และ graph view โดยคลิกที่ task จากเมนูนี้เลือกดู context metadata ของ **task instance** ได้ เช่น

- drill down เพื่อดูและแก้ไขรายละเอียดหลายอย่างของ task instance
- เปิดดู log file ของ task

---

## Code View

ปุ่ม **Code** แสดง Python source code ทั้งหมดที่กำหนด DAG ทำให้เห็นองค์ประกอบหลัก เช่น library imports และ task definition แต่ละตัว ซึ่งในตัวอย่างเป็นการเรียก BashOperator

---

## Task Duration View

คลิก **Task Duration** เพื่อดูกราฟ timeline ของระยะเวลารันแต่ละ task ในหลาย run ใช้ดูว่า task มี performance เป็นอย่างไรเมื่อเวลาผ่านไป และสลับเลือก task เพื่อ highlight ข้อมูลของ n run ล่าสุดได้

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Apache Airflow | เครื่องมือ orchestration ที่แทน workflow ด้วย DAG และรัน task ผ่าน operator เช่น Bash operator และ Python operator |
| Airflow UI | web interface ของ Apache Airflow สำหรับดู สำรวจ และจัดการ DAG, task และประวัติการรัน |
| DAG (Directed Acyclic Graph) | โครงสร้างกราฟที่ใช้แทน workflow เป็น task และ dependency โดยไม่มี cycle ย้อนกลับ ใช้ใน Apache Airflow |
| DAGs View | หน้าแรกโดย default ของ Airflow UI เป็นตารางแสดงข้อมูลของ DAG ทุกตัวใน environment |
| DAG Owner | ชื่อเจ้าของ DAG ที่แสดงใน DAGs view |
| DAG Run | การรัน DAG หนึ่งรอบ |
| Cron syntax | รูปแบบ 5 ฟิลด์ (minute, hour, day of month, month, day of week) บวก command ที่ใช้กำหนดตารางเวลาของ cron job |
| Pause Toggle | ปุ่มสลับใน Airflow UI สำหรับ pause หรือ unpause DAG |
| Production Environment | environment ที่ระบบทำงานจริง |
| Grid View | มุมมองของ DAG ที่แสดง timeline สถานะของ DAG และ task ในแต่ละ run |
| Base Date | วันที่อ้างอิงใน grid view ใช้เลือกร่วมกับจำนวน run ที่ต้องการแสดง |
| Graph View | มุมมองที่แสดง task ของ DAG และ dependency ระหว่าง task เป็นกราฟ |
| Task Dependency | ความสัมพันธ์ระหว่าง task ที่กำหนดว่า task ไหนต้องรันก่อน แทนด้วย directed edge ใน DAG |
| Operator (Airflow) | template สำเร็จรูปสำหรับกำหนด task ใน Airflow เช่น Bash operator และ Python operator |
| BashOperator | operator สำหรับรันคำสั่ง bash |
| PythonOperator | operator สำหรับรันโค้ด Python |
| Task Instance | task ตัวหนึ่งใน DAG run รอบหนึ่ง ซึ่งมีสถานะ รายละเอียด และ log ของตัวเอง |
| Task Instance Context Menu | เมนูที่เปิดจากการคลิก task ใน grid view หรือ graph view เพื่อดูหรือแก้ไขรายละเอียด และดู log |
| Context Metadata (Airflow) | ข้อมูลประกอบของ task instance หนึ่ง ๆ ที่เลือกดูได้จาก UI |
| Task Log | บันทึกข้อความที่เกิดจากการรัน task ใช้ตรวจสอบว่าเกิดอะไรขึ้นระหว่างรัน |
| Code View | มุมมองที่แสดง Python source code ทั้งหมดที่กำหนด DAG |
| Task Duration View | กราฟตาม timeline ที่แสดงระยะเวลารันของแต่ละ task ในหลาย run |

---

## ❓ My Questions & Gaps

- [ ] การเปิด pause toggle หมายถึง DAG "รันใน production" จริงหรือหมายถึงแค่ unpause ให้ scheduler trigger ได้ และ UI แยก environment (dev / production) อย่างไร
- [ ] ค่า owner ของ DAG กำหนดจากตรงไหนในไฟล์ DAG และมีผลต่อ permission หรือไม่
- [ ] pause DAG ขณะที่ task กำลังรันอยู่ task นั้นจะหยุดทันทีหรือรันต่อจนจบ
- [ ] การแก้ไขรายละเอียดหรือสถานะของ task instance จาก context menu (เช่น clear, mark success) มีผลกับ downstream task อย่างไร
- [ ] UI ของ Airflow version ที่ใช้ใน lab ตรงกับในวิดีโอหรือไม่ เพราะชื่อและตำแหน่งของ view อาจต่างกันตาม version

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
