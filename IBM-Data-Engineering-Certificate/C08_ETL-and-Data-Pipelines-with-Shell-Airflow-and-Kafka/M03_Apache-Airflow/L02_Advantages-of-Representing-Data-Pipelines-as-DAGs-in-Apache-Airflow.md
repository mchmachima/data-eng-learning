
`Tags: Airflow, DAG, operator, scheduler, workflow-as-code`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M03 Apache Airflow                        |
| **Lesson**        | L02 Advantages of Representing Data Pipelines as DAGs in Apache Airflow |
| **Date studied**  | 2026-12-02                                |

---

## Table of Contents

- [Overview](#overview)
- [What Is a DAG](#what-is-a-dag)
- [Workflows as DAGs](#workflows-as-dags)
- [Tasks and Operators](#tasks-and-operators)
- [DAG Definition File](#dag-definition-file)
- [Airflow Scheduler](#airflow-scheduler)
- [Advantages of Workflows as Code](#advantages-of-workflows-as-code)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบายว่า DAG คืออะไร และ Apache Airflow ใช้ DAG แทน data pipeline อย่างไร ตั้งแต่โครงสร้างของไฟล์ที่ใช้กำหนด DAG ไปจนถึงการ deploy ด้วย scheduler ประเด็นสำคัญคือเมื่อ workflow ถูกเขียนเป็นโค้ด เราจะดูแลและพัฒนา pipeline ร่วมกันได้ง่ายขึ้น

---

## What Is a DAG

**DAG (Directed Acyclic Graph)** เป็นกราฟชนิดพิเศษ แยกความหมายได้ตามนี้

| คำ | ความหมาย |
| --- | --- |
| Directed | edge ทุกเส้นมีทิศทาง จาก node เริ่มต้นไปยังอีก node หนึ่ง |
| Acyclic | ไม่มี loop คือไม่มีลำดับของ directed edge ที่วนกลับมายัง node เดิม |
| Graph | ประกอบด้วย **node** (วงกลม) และ **edge** (เส้นเชื่อมระหว่าง node คู่หนึ่ง) |

ตัวอย่าง DAG ที่ง่ายที่สุด (ไม่นับกรณี trivial) มี directed edge เส้นเดียว เชื่อม root node หนึ่งตัวไปยัง terminal node หนึ่งตัว

**Tree** (เช่น family tree หรือโครงสร้าง directory) เป็น DAG ทุกกรณี แต่ DAG ไม่จำเป็นต้องเป็น tree เพราะ DAG ยอมให้ node หนึ่งมี parent หลายตัว และมี node ที่ไม่มี parent ได้หลายตัว

แผนภาพด้านล่างเป็น DAG ที่ไม่ใช่ tree เพราะมี root สองตัว (A, B) และ C มี parent สองตัว

```mermaid
flowchart LR
    A((A)) --> C((C))
    B((B)) --> C
    C --> D((D))
```

---

## Workflows as DAGs

Airflow ใช้ DAG แทน workflow หรือ pipeline

| ส่วนของ DAG | สิ่งที่แทนใน pipeline |
| --- | --- |
| Node | task หนึ่งงาน |
| Directed edge | dependency ระหว่าง task สองงาน คือลำดับที่ต้องรัน |

DAG จึงกำหนดว่า **ต้องรัน task อะไร** และ **รันตามลำดับใด** โดย DAG เขียนเป็น Python script ทำให้ task, dependency และคำสั่งเรื่อง scheduling ทั้งหมดอยู่ในรูปโค้ด

---

## Tasks and Operators

task ใน DAG เขียนด้วย Python เช่นเดียวกัน และแต่ละ task implement **operator** ซึ่งเป็นตัวกำหนดว่า task นั้นทำอะไร

| Operator | ใช้ทำอะไร |
| --- | --- |
| PythonOperator | รันโค้ด Python |
| SQL operator | รัน SQL query |
| BashOperator | รันคำสั่ง bash |
| Email operator | ส่ง email |
| HTTP request operator | ส่ง HTTP request |
| Sensor | poll รอจนถึงเวลาหรือเงื่อนไขที่กำหนด |

**Sensor** เป็น operator กลุ่มหนึ่ง ตัวอย่างเช่นตรวจทุก 30 วินาทีว่ามีไฟล์อยู่แล้วหรือยัง หรือ DAG อีกตัวรันเสร็จแล้วหรือยัง

---

## DAG Definition File

ไฟล์ DAG เป็น Python script ที่แบ่งเป็น 5 logical block

| ลำดับ | Block | หน้าที่ |
| --- | --- | --- |
| 1 | Library imports | import library ที่ต้องใช้ เช่น `from airflow import DAG` |
| 2 | DAG arguments | กำหนด default argument ของ DAG เช่น start date |
| 3 | DAG definition | สร้าง (instantiate) DAG และส่ง default argument เข้าไป |
| 4 | Task definitions | กำหนด task แต่ละตัว ซึ่งคือ node ของ DAG |
| 5 | Task pipeline | ระบุ dependency ระหว่าง task |

ตัวอย่างในวิดีโอมี task สองตัวที่เป็น BashOperator โดย task 2 ขึ้นกับผลของ task 1 โค้ดด้านล่างเขียนขึ้นเพื่อประกอบคำอธิบาย ไม่ได้คัดลอกจากหน้าจอในวิดีโอ ชื่อและค่าต่าง ๆ จึงเป็นค่าสมมติ

```python
# Example DAG with two bash tasks, showing the five blocks (illustrative, Airflow 2.4+)

# 1. Library imports
from datetime import datetime, timedelta

from airflow import DAG
from airflow.operators.bash import BashOperator

# 2. DAG arguments
default_args = {
    "start_date": datetime(2026, 1, 1),
}

# 3. DAG definition
dag = DAG(
    "example_dag",
    default_args=default_args,
    schedule=timedelta(days=1),  # older versions use schedule_interval
)

# 4. Task definitions
task1 = BashOperator(task_id="task1", bash_command="echo 'task 1'", dag=dag)
task2 = BashOperator(task_id="task2", bash_command="echo 'task 2'", dag=dag)

# 5. Task pipeline: task2 runs after task1
task1 >> task2
```

---

## Airflow Scheduler

การเขียน DAG เสร็จยังไม่ถือว่า deploy แล้ว **Airflow Scheduler** ออกแบบให้รันเป็น persistent service ใน production environment และใช้ deploy workflow ไปยัง worker หลายตัว โดยทำตาม task และ dependency ที่ระบุไว้ใน DAG

ลำดับการทำงานหลังจาก start scheduler instance มีดังนี้

```mermaid
flowchart LR
    A[Start Scheduler] --> B[DAG starts based on start date]
    B --> C[Trigger subsequent DAG runs per schedule interval]
    C --> D[Tasks run on workers following dependencies]
```

---

## Advantages of Workflows as Code

ข้อดีสำคัญของการแทน data pipeline ด้วย DAG ใน Airflow คือ pipeline ถูกเขียนเป็นโค้ด

| ข้อดี | รายละเอียด |
| --- | --- |
| Maintainable | developer อ่านโค้ดแล้วเข้าใจได้ชัดเจนว่ากำหนดอะไรไว้ |
| Versionable | ติดตามการแก้ไขโค้ดด้วย version control เช่น Git |
| Collaborative | ทีม developer ร่วมกันพัฒนาและดูแลโค้ดของทั้ง workflow ได้ง่าย |
| Testable | การแก้ไขสามารถผ่าน unit test เพื่อยืนยันว่าโค้ดยังทำงานตามที่ตั้งใจ |

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Graph | โครงสร้างที่ประกอบด้วย node และ edge ที่เชื่อมระหว่าง node |
| Node | จุด (วงกลม) ในกราฟ ใน Airflow แต่ละ node คือ task หนึ่งงาน |
| Edge | เส้นที่เชื่อม node สองตัวในกราฟ ใน Airflow คือ dependency ระหว่าง task |
| Directed Graph | กราฟที่ edge ทุกเส้นมีทิศทาง จาก node เริ่มต้นไปยังอีก node หนึ่ง |
| Acyclic | คุณสมบัติของกราฟที่ไม่มีวงวน คือเดินตามทิศของ edge แล้วกลับมาที่ node เดิมไม่ได้ |
| DAG (Directed Acyclic Graph) | โครงสร้างกราฟที่ใช้แทน workflow เป็น task และ dependency โดยไม่มี cycle ย้อนกลับ ใช้ใน Apache Airflow |
| Root Node | node ที่ไม่มี parent คือไม่มี edge ชี้เข้า |
| Terminal Node | node ปลายทางที่ไม่มี edge ชี้ออกต่อ |
| Tree | กราฟแบบลำดับชั้นที่มี root เดียว และ node อื่นมี parent เดียว เช่น family tree หรือโครงสร้าง directory |
| Task (Airflow) | หน่วยงานใน DAG ที่กำหนดว่าต้องทำอะไร |
| Task Dependency | ความสัมพันธ์ระหว่าง task ที่กำหนดว่า task ไหนต้องรันก่อน แทนด้วย directed edge ใน DAG |
| Operator (Airflow) | template สำเร็จรูปสำหรับกำหนด task ใน Airflow เช่น Bash operator และ Python operator |
| PythonOperator | operator สำหรับรันโค้ด Python |
| SQL Operator | operator สำหรับรัน SQL query |
| BashOperator | operator สำหรับรันคำสั่ง bash |
| Email Operator | operator สำหรับส่ง email |
| HTTP Operator | operator สำหรับส่ง HTTP request |
| Sensor (Airflow) | ส่วนประกอบที่ใช้สร้าง task ร่วมกับ operator โดยทั่วไปใช้รอให้เงื่อนไขหรือ event เกิดขึ้นก่อนทำงานต่อ |
| DAG Definition File | Python script ที่กำหนดโครงสร้าง task, dependency และการตั้งเวลาของ DAG |
| DAG Arguments | ค่า default ของ DAG ที่กำหนดไว้ใน script เช่น start date |
| DAG Instantiation | block ใน DAG script ที่สร้าง object ของ DAG และส่ง argument เข้าไป เรียกอีกอย่างว่า DAG definition |
| Task Pipeline | block สุดท้ายของ DAG script ที่ระบุ dependency ระหว่าง task |
| Scheduler (Airflow) | องค์ประกอบที่ trigger workflow ตามเวลาและส่ง task ให้ executor |
| Worker (Airflow) | ตัวที่รัน task ที่ executor มอบหมายให้ |
| Start Date (Airflow) | วันเริ่มต้นที่กำหนดในโค้ด ซึ่ง DAG จะเริ่มรันตามค่านี้ |
| Schedule Interval | รอบเวลาที่กำหนดว่า scheduler จะ trigger DAG run ครั้งถัดไปเมื่อใด |
| DAG Run | การรัน DAG หนึ่งรอบ |
| Workflow as Code | แนวทางกำหนด workflow ด้วยโค้ด ทำให้ maintain, version, ทำงานร่วมกัน และทดสอบได้ |
| Version Control | ระบบติดตามการแก้ไขโค้ดย้อนหลังได้ เช่น Git |
| Unit testing | วิธีการตรวจสอบว่า unit ทำงานถูกต้องตามที่ออกแบบไว้ |

---

## ❓ My Questions & Gaps

- [ ] ถ้ากำหนด start date ย้อนหลังไปในอดีต scheduler จะรัน DAG run ย้อนหลังให้ครบทุกรอบหรือไม่ (เกี่ยวกับ `catchup`)
- [ ] DAG run แรกเกิดขึ้นตรงกับ start date เลย หรือรอให้ครบหนึ่ง schedule interval ก่อน
- [ ] sensor ที่ poll เป็นเวลานานจะกิน worker slot ตลอดหรือไม่ และ `poke` กับ `reschedule` mode ต่างกันอย่างไร
- [ ] unit test สำหรับ DAG ควรทดสอบอะไรบ้าง เช่น การ import ไฟล์ DAG, โครงสร้าง dependency หรือ logic ของแต่ละ task

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
