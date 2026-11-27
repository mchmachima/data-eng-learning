# ETL Techniques

`Tags: ETL, data-pipeline, staging-area, DAG, Airflow, ETL-tools`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M02 ETL and Data Pipelines: Tools and Techniques |
| **Lesson**        | L01 ETL Using Shell Script                |
| **Date studied**  | 2026-09-22                                |

---

## Table of Contents

- [Overview](#overview)
- [Extract, Transform, and Load Stages](#extract-transform-and-load-stages)
- [Common Transformation Techniques](#common-transformation-techniques)
- [ETL Workflows as Data Pipelines](#etl-workflows-as-data-pipelines)
- [Staging Areas](#staging-areas)
- [ETL Workflows as DAGs](#etl-workflows-as-dags)
- [Popular ETL Tools](#popular-etl-tools)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้เป็นภาพรวมของกระบวนการ ETL (Extract, Transform, Load) ทั้งสามขั้นตอน ตั้งแต่การดึงข้อมูลจากแหล่งที่หลากหลาย การแปลงข้อมูลใน staging area ไปจนถึงการโหลดเข้าสู่ระบบปลายทาง นอกจากนี้ยังอธิบายว่า ETL workflow ถูกออกแบบให้เป็น data pipeline และแทนด้วย DAG (directed acyclic graph) ได้อย่างไร เช่นใน Apache Airflow พร้อมทั้งแนะนำเครื่องมือ ETL ยอดนิยมที่ใช้กันในอุตสาหกรรม

---

## Extract, Transform, and Load Stages

ETL ประกอบด้วย 3 ขั้นตอนหลักที่ทำงานต่อเนื่องกัน โดยมี staging area เป็นพื้นที่กลางสำหรับเตรียมข้อมูลก่อนโหลดเข้าปลายทาง

```mermaid
flowchart LR
    S1[Source: sensor/IoT] --> E[Extract]
    S2[Source: unstructured docs/emails] --> E
    S3[Source: streaming/social media] --> E
    S4[Source: enterprise DB/DW] --> E
    E --> ST[Staging Area]
    ST --> T[Transform]
    T --> L[Load]
    L --> D1[(Database)]
    L --> D2[(Data Warehouse / Mart / Lake)]
```

- **Extract** — ดึงข้อมูลจากระบบต้นทางที่หลากหลาย ข้อมูลอาจเป็น raw data ดิบ ๆ เช่นจาก sensor/IoT, unstructured data เช่นเอกสารสแกนหรืออีเมล, streaming data แบบ near real-time จาก social media หรือธุรกรรมซื้อขายหุ้น หรือมาจากฐานข้อมูล/data warehouse ที่มีอยู่แล้ว
- **Transform** — ขั้นตอนที่ apply กฎและกระบวนการต่าง ๆ กับข้อมูล เพื่อเตรียมให้พร้อมสำหรับปลายทาง มักทำใน staging area โดยข้อมูลจะถูก clean ให้เชื่อถือได้ และ conform ให้เข้ากันได้กับระบบปลายทาง
- **Load** — เขียนข้อมูลที่แปลงแล้วลงปลายทาง ซึ่งอาจง่ายเพียงไฟล์ CSV หรือซับซ้อนอย่าง data warehouse, data mart หรือ data lake การโหลดต้องผ่าน integrity constraints ของ schema ปลายทาง เช่น uniqueness, referential integrity และ mandatory fields เพื่อรับประกันคุณภาพข้อมูล

---

## Common Transformation Techniques

นอกจาก cleaning และ conforming พื้นฐานแล้ว ขั้นตอน transform ยังครอบคลุมเทคนิคย่อยอีกหลายแบบ ขึ้นอยู่กับความต้องการของแต่ละ pipeline

- **Cleaning** — แก้ไข error หรือค่าที่ขาดหายไป (missing values)
- **Filtering** — เลือกเฉพาะข้อมูลที่จำเป็นต้องใช้
- **Joining** — รวมข้อมูลจากหลายแหล่งเข้าด้วยกัน
- **Normalizing** — แปลงข้อมูลให้อยู่ในหน่วยเดียวกัน
- **Data Structuring** — แปลงจาก format หนึ่งเป็นอีก format เช่น JSON, XML หรือ CSV ให้กลายเป็นตารางฐานข้อมูล
- **Feature Engineering** — สร้าง KPI สำหรับ dashboard หรือโมเดล machine learning
- **Anonymizing and Encrypting** — ปกป้องความเป็นส่วนตัวและความปลอดภัยของข้อมูล
- **Sorting** — เรียงลำดับข้อมูลเพื่อเพิ่มประสิทธิภาพการค้นหา
- **Aggregating** — สรุปข้อมูลละเอียด (granular) ให้เป็นภาพรวม

---

## ETL Workflows as Data Pipelines

โดยทั่วไป ETL workflow ถูกออกแบบมาอย่างพิถีพิถันเพื่อตอบโจทย์ทั้งด้านเทคนิคและผู้ใช้งานปลายทาง ในอดีตความแม่นยำ (accuracy) ถูกให้ความสำคัญมากกว่าความเร็ว แต่ประสิทธิภาพก็ยังเป็นปัจจัยสำคัญในการลดต้นทุนทรัพยากร

เพื่อเพิ่มประสิทธิภาพ ข้อมูลจะถูกป้อนผ่าน pipeline เป็น packet เล็ก ๆ โดยขณะที่ packet หนึ่งกำลังถูก extract packet ก่อนหน้ากำลังถูก transform และอีก packet กำลังถูก load พร้อมกัน ทำให้ข้อมูลไหลผ่าน workflow ได้อย่างต่อเนื่องไม่สะดุด และ bottleneck ที่เหลือมักแก้ได้ด้วยการ parallelize งานที่ช้า

ETL pipeline แบบดั้งเดิมมักประมวลผลข้อมูลเป็น batch ตามตารางเวลาที่ทำซ้ำ (เช่น รายชั่วโมงถึงรายวัน) เช่น ย้ายข้อมูลจากระบบ OLTP ไปยังระบบ OLAP เพื่อวิเคราะห์ข้อมูลย้อนหลังปริมาณมาก อย่างไรก็ตาม batch ไม่จำเป็นต้องเป็นคาบเวลาคงที่เสมอไป แต่สามารถถูก trigger ได้จาก:

- ข้อมูลต้นทางมีขนาดถึง threshold ที่กำหนด
- เกิดเหตุการณ์ที่ต้องสนใจ เช่น ระบบตรวจจับผู้บุกรุก (intruder alert)
- คำขอแบบ on-demand เช่นจากเว็บแอปสตรีมมิงเพลงหรือวิดีโอ

---

## Staging Areas

ETL pipeline มักถูกใช้เพื่อรวมข้อมูลจากระบบที่แยกกันอยู่ (siloed) ภายในองค์กร ซึ่งอาจมาจากคนละ vendor คนละสถานที่ หรือคนละแผนก ทำให้เพิ่มความซับซ้อนในการดำเนินงาน ตัวอย่างเช่น ระบบ cost accounting OLAP อาจต้องดึงข้อมูลจากระบบ OLTP ที่แยกกันของแผนก payroll, sales และ purchasing

```mermaid
flowchart LR
    P[Payroll OLTP] --> ST[Staging Area]
    SA[Sales OLTP] --> ST
    PU[Purchasing OLTP] --> ST
    ST --> OLAP[Cost Accounting OLAP]
```

staging area ในตัวอย่างนี้ทำหน้าที่จัดการ change detection ของข้อมูลใหม่หรือที่ถูกแก้ไขจากระบบต้นทาง จัดการการอัปเดตข้อมูล และทำ transformation ที่จำเป็นเพื่อ conform และรวมข้อมูลก่อน load เข้า OLAP

---

## ETL Workflows as DAGs

ETL workflow อาจมีความซับซ้อนสูง การแตกรายละเอียดออกเป็น task ย่อยและกำหนด dependency ระหว่าง task เหล่านั้นช่วยควบคุมความซับซ้อนได้ดีขึ้น เครื่องมือจัดการ workflow อย่าง Apache Airflow ใช้แนวคิดนี้โดยแทน workflow ด้วย **DAG (directed acyclic graph)**

```mermaid
flowchart LR
    A[runme_0] --> D[run_after_loop]
    B[runme_1] --> D
    C[runme_2] --> D
    E[also_run_this] --> D
    D --> F[run_this_last]
```

จาก DAG ตัวอย่าง: task `runme_j` (สามตัว) และ `also_run_this` รันพร้อมกัน เมื่อ `runme_j` ทั้งหมดเสร็จ `run_after_loop` จึงเริ่มทำงาน และสุดท้าย `run_this_last` จะทำงานก็ต่อเมื่อทุก task ก่อนหน้าเสร็จสมบูรณ์แล้วเท่านั้น

Airflow แสดง task ผ่าน template สำเร็จรูปที่เรียกว่า **operator** เช่น Bash operator สำหรับรัน Bash code และ Python operator สำหรับรัน Python code ทำให้ Airflow มีความยืดหยุ่นสูงในการนำ ETL pipeline และ workflow อื่น ๆ ขึ้น production

---

## Popular ETL Tools

เครื่องมือ ETL ระดับองค์กรสมัยใหม่มักมีคุณสมบัติร่วมกัน เช่น automation แบบเต็มรูปแบบ, คำแนะนำกฎ ETL อัตโนมัติ, drag-and-drop interface แบบ no-code, การช่วยคำนวณ transformation ที่ซับซ้อน และการรองรับความปลอดภัย/compliance เช่น การเข้ารหัสข้อมูลและมาตรฐาน HIPAA, GDPR

| Tool | ประเภท | จุดเด่น |
| --- | --- | --- |
| Talend Open Studio | Open-source | รองรับ big data, data warehousing, data profiling, drag-and-drop GUI, generate Java code อัตโนมัติ, เชื่อมต่อ data warehouse ได้หลากหลาย |
| AWS Glue | Managed cloud service | เตรียมข้อมูลสำหรับ analytics, แนะนำ schema ให้อัตโนมัติ, สร้าง ETL job ผ่าน AWS Console |
| IBM InfoSphere DataStage | Enterprise (part of Information Server) | ออกแบบ/พัฒนา/รัน ETL และ ELT job, drag-and-drop GUI, ใช้ parallel processing และ enterprise connectivity บน platform ที่ scale ได้สูง |
| Alteryx | Self-service analytics platform | drag-and-drop เข้าถึงง่าย ไม่ต้องเขียน SQL หรือโค้ดเพื่อสร้าง pipeline |
| Apache Airflow (+ Python) | Open-source, configuration-as-code | author/schedule/monitor workflow แบบเขียนโปรแกรม, scale รองรับ Big Data, เชื่อมต่อ cloud platform ได้ |
| Pandas (Python library) | Open-source library | ทำงานกับ data frame แบบตาราง เหมาะกับ ETL, data exploration และ prototyping แต่ scale ไปสู่ Big Data ได้ไม่ดีนัก |

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| ETL | Extract, Transform, Load — กระบวนการดึงข้อมูลจากหลายแหล่ง แปลงให้เป็น format เดียวกัน แล้วโหลดเข้าสู่ปลายทางใหม่ |
| Staging Area | พื้นที่ทำงานกลางที่ใช้พักและเตรียมข้อมูลระหว่างขั้นตอน extract กับ load เพื่อ clean และ conform ข้อมูล |
| Integrity Constraints | กฎของ schema ปลายทางที่ต้องผ่านตอน load เช่น uniqueness, referential integrity และ mandatory fields |
| OLTP | Online Transaction Processing — ระบบที่เน้นบันทึกธุรกรรมแบบ real-time เช่นระบบขายหน้าร้าน |
| OLAP | Online Analytical Processing — ระบบที่เน้นวิเคราะห์ข้อมูลปริมาณมากย้อนหลัง |
| Data Warehouse | ระบบจัดเก็บข้อมูลรวมศูนย์สำหรับการวิเคราะห์ มักเป็นปลายทางของ ETL pipeline |
| Data Mart | พื้นที่จัดเก็บข้อมูลย่อยที่โฟกัสเฉพาะกลุ่มผู้ใช้หรือหัวข้อใดหัวข้อหนึ่ง |
| Data Lake | พื้นที่จัดเก็บข้อมูลดิบตามสภาพเดิม เปิดให้ transform แบบ on-demand |
| DAG (Directed Acyclic Graph) | โครงสร้างกราฟที่ใช้แทน workflow เป็น task และ dependency โดยไม่มี cycle ย้อนกลับ |
| Apache Airflow | เครื่องมือ orchestration ที่แทน workflow ด้วย DAG และรัน task ผ่าน operator |
| Operator (Airflow) | template สำเร็จรูปสำหรับกำหนด task ใน Airflow เช่น Bash operator และ Python operator |
| Batch Processing | การประมวลผลข้อมูลเป็นชุดตามรอบเวลาหรือเหตุการณ์ที่กำหนด แทนการประมวลผลทีละรายการแบบต่อเนื่อง |

---

## ❓ My Questions & Gaps

- [ ] transformation technique ทั้ง 9 แบบที่กล่าวถึง (cleaning, filtering, joining ฯลฯ) มีลำดับที่ควรทำก่อน-หลังกันหรือไม่ หรือขึ้นอยู่กับแต่ละ pipeline ทั้งหมด
- [ ] ในทางปฏิบัติ ทีมงานตัดสินใจอย่างไรว่าจะเลือกใช้เครื่องมือแบบ drag-and-drop no-code (เช่น Alteryx, Talend) หรือแบบ configuration-as-code (เช่น Airflow) สำหรับ use case หนึ่ง ๆ
- [ ] DAG ใน Airflow ป้องกันไม่ให้เกิด cycle (วนกลับ) ได้อย่างไรในทางเทคนิค

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในเนื้อหานี้)*
