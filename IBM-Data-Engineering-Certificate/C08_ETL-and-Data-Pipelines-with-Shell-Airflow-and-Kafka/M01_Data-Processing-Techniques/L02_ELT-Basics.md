# ELT Basics

`Tags: ELT, data-pipeline, cloud-computing, data-engineering`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L02 ELT Basics                            |
| **Date studied**  | 2026-09-17                                |

---

## Table of Contents

- [Overview](#overview)
- [What is an ELT Process](#what-is-an-elt-process)
- [ELT vs ETL](#elt-vs-etl)
- [Use Cases for ELT](#use-cases-for-elt)
- [Why is ELT Emerging](#why-is-elt-emerging)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ต่อยอดจาก ETL Fundamentals โดยแนะนำ ELT (Extract, Load, Transform) ซึ่งเป็น pipeline methodology ที่คล้ายกับ ETL แต่สลับลำดับขั้นตอน transform กับ load เนื้อหาครอบคลุมความหมายของ ELT, use case ที่เหมาะกับ ELT โดยเฉพาะในบริบท big data และ high performance computing, และเหตุผลที่ ELT กำลังเป็นเทรนด์ที่เติบโตขึ้นเรื่อย ๆ เนื่องจากการเติบโตของ cloud computing

---

## What is an ELT Process

ELT ย่อมาจาก Extract, Load, Transform เป็น automated data pipeline engineering methodology ที่คล้ายกับ ETL ตรงที่มี stage เดียวกัน แต่ลำดับการทำงานต่างกัน

```mermaid
flowchart LR
    A[Extract<br/>อ่านข้อมูลจากทุกแหล่ง แบบ asynchronous] --> B[Load<br/>โหลดข้อมูลดิบเข้าปลายทางใหม่ทันที]
    B --> C[Transform<br/>แปลงข้อมูลแบบ on-demand ที่ปลายทาง]
```

- **Extraction** — เหมือนกับ ETL คือดึงข้อมูลจากทุกแหล่ง มักอ่านแบบ asynchronous เข้าสู่ application
- **Loading** — โหลดข้อมูลดิบ (raw data) เข้าสู่ปลายทางใหม่ตามสภาพเดิม โดยไม่ผ่านการแปลงก่อน ปลายทางมักเป็น analytics platform ที่ซับซ้อน เช่น data lake
- **Transformation** — เกิดขึ้นที่ปลายทางแบบ dynamic กว่า ETL มาก เครื่องมือ analytics ที่ปลายทางเปิดให้ทำ interactive, on-demand exploration และ visualization รวมถึง advanced analytics เช่น modeling และ prediction

---

## ELT vs ETL

| แง่มุม | ETL | ELT |
| --- | --- | --- |
| ลำดับขั้นตอน | Extract → Transform → Load | Extract → Load → Transform |
| ข้อมูลที่โหลดเข้า | ข้อมูลที่ transform แล้ว | ข้อมูลดิบ (raw) |
| ปลายทางทั่วไป | Data warehouse / data mart | Data lake / analytics platform ที่ทันสมัย |
| ความยืดหยุ่นของ transform | คงที่ กำหนดไว้ล่วงหน้า | Dynamic, on-demand, ปรับได้หลายรูปแบบ |
| ความเสี่ยงข้อมูลสูญหาย | มีโอกาสสูญเสียข้อมูลระหว่าง transform | ต่ำกว่า เพราะเก็บ replica ของข้อมูลต้นฉบับไว้ |

---

## Use Cases for ELT

Use case ของ ELT มักอยู่ในขอบเขตของ high performance computing และ big data

- รองรับความผันผวนและ scale ขนาดใหญ่ที่มาพร้อมกับ big data product
- คำนวณ real-time analytics บน streaming big data
- รวมข้อมูลจากแหล่งที่กระจายตัวอยู่ทั่วโลก (highly distributed)

ในแง่ความเร็ว การย้ายข้อมูล (moving data) มักเป็นคอขวด (bottleneck) มากกว่าการประมวลผลข้อมูล ยิ่งย้ายข้อมูลน้อยเท่าไหร่ยิ่งดี ดังนั้น ELT จึงเหมาะเมื่อต้องการความยืดหยุ่นในการสร้าง data product หลายแบบจากแหล่งข้อมูลเดียวกัน

---

## Why is ELT Emerging

- **Cloud computing เติบโตอย่างรวดเร็ว** — รองรับข้อมูล asynchronous ปริมาณมากที่กระจายอยู่ทั่วโลกได้ง่าย ทรัพยากรแทบไม่จำกัดและ scale ตามความต้องการได้ (on-demand) ต่างจาก on-premises hardware ที่ต้องจ่ายตามที่ใช้จริงเท่านั้น ไม่ต้องกังวลเรื่อง under-utilizing resource
- **แยกขั้นตอนการย้ายข้อมูลกับการประมวลผลข้อมูลออกจากกันได้ชัดเจน** — cloud computing รองรับทั้งสองงานได้ดีอยู่แล้ว
- **ความยืดหยุ่นในการ transform** — มีเหตุผลและวิธี transform ข้อมูลได้หลากหลาย ELT จึงเปิดให้สร้าง application ได้หลายแบบจากข้อมูลต้นทางเดียวกัน
- **ไม่มีข้อมูลสูญหาย (no information loss)** — เพราะทำงานกับ replica ของข้อมูลต้นฉบับ ต่างจาก transformation แบบเดิมที่อาจทำให้ข้อมูลสูญหายไปตั้งแต่ต้นทาง (upstream) และหากไม่เก็บ raw data ไว้ ข้อมูลนั้นอาจสูญหายอย่างถาวร

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| ELT | Extract, Load, Transform — pipeline methodology ที่โหลดข้อมูลดิบเข้าปลายทางก่อน แล้วค่อย transform ทีหลัง |
| Data Lake | analytics platform ปลายทางที่เก็บข้อมูลดิบไว้ตามสภาพเดิม เปิดให้ transform แบบ on-demand ได้ |
| Asynchronous | ลักษณะการอ่าน/ส่งข้อมูลที่ไม่ต้องรอกันเป็นลำดับ ทำให้จัดการข้อมูลปริมาณมากจากหลายแหล่งพร้อมกันได้ |
| High Performance Computing (HPC) | การประมวลผลข้อมูลปริมาณมากด้วยพลังการคำนวณสูง มักเกี่ยวข้องกับ big data |
| Real-time Analytics | การวิเคราะห์ข้อมูลทันทีขณะที่ข้อมูลไหลเข้ามา เช่นบน streaming big data |
| Bottleneck | จุดคอขวดที่ทำให้กระบวนการทำงานช้าลง ในบริบทนี้คือการย้ายข้อมูล (moving data) ที่มักช้ากว่าการประมวลผล |
| Cloud Computing | การใช้ทรัพยากรคอมพิวเตอร์ (compute, storage) ผ่านผู้ให้บริการบนอินเทอร์เน็ต จ่ายตามการใช้งานจริงและ scale ได้ตามต้องการ |
| On-premises | รูปแบบที่ hardware และระบบตั้งอยู่ในสถานที่ขององค์กรเอง ต่างจาก cloud computing |
| Information Loss | การสูญเสียข้อมูลที่อาจเกิดขึ้นระหว่างกระบวนการ transformation โดยเฉพาะถ้าไม่เก็บ raw data ต้นฉบับไว้ |

---

## ❓ My Questions & Gaps

- [x] ในทางปฏิบัติ เครื่องมือใดบ้างที่นิยมใช้ทำ ELT บน cloud (เช่น Snowflake, BigQuery, Databricks) และแตกต่างจากเครื่องมือ ETL แบบเดิมอย่างไร
  - **คำตอบ:** เครื่องมือ ELT บน cloud ที่นิยมได้แก่ **Snowflake**, **Google BigQuery**, **Databricks (Delta Lake)**, และ **Amazon Redshift** ซึ่งทำหน้าที่เป็นทั้งปลายทาง (data lake/lakehouse หรือ data warehouse ที่ scale ได้) และเครื่องมือ transform ในตัว มักใช้คู่กับเครื่องมือ orchestration/transformation เช่น **dbt (data build tool)** ที่ใช้ SQL เขียน transformation logic โดยรันบนฐานข้อมูลปลายทางโดยตรง (in-warehouse transformation) ต่างจากเครื่องมือ ETL แบบเดิม เช่น Informatica, Talend, หรือ SSIS ที่มักมี transformation engine แยกต่างหาก (ต้องดึงข้อมูลออกมาประมวลผลนอกฐานข้อมูลก่อน) จุดต่างหลักคือเครื่องมือ ELT อาศัย compute power มหาศาลของ cloud data warehouse/lakehouse ในการ transform ข้อมูลจำนวนมากได้เร็วกว่า และมักออกแบบมาให้ non-engineer เขียน transformation logic ได้ง่ายกว่าด้วย SQL
- [x] เมื่อข้อมูลดิบถูกโหลดเข้า data lake โดยไม่ผ่านการทำความสะอาดก่อน จะมีวิธีป้องกันไม่ให้ data lake กลายเป็น "data swamp" ได้อย่างไร
  - **คำตอบ:** ป้องกันได้ด้วย **data governance** ที่รัดกุม ได้แก่ (1) ทำ **metadata management/data catalog** เพื่อบันทึกว่าข้อมูลแต่ละก้อนมาจากไหน มี schema อย่างไร เพื่อไม่ให้ค้นหาไม่เจอ (2) กำหนด **data lineage** เพื่อย้อนรอยที่มาของข้อมูลได้ (3) จัดโครงสร้าง storage เป็น zone/layer เช่น raw → cleaned → curated (บางครั้งเรียก bronze/silver/gold ตามแนวคิดของ Databricks) เพื่อไม่ให้ทุกคนใช้ raw data ปนกับข้อมูลที่ผ่านการทำความสะอาดแล้ว (4) ตั้ง **access control และ data quality check** เป็นระยะ และ (5) มี **data steward** หรือทีมที่รับผิดชอบดูแลคุณภาพและมาตรฐานของข้อมูลอย่างต่อเนื่อง หากไม่มีกลไกเหล่านี้ data lake จะกลายเป็น data swamp ที่มีข้อมูลสะสมมากแต่ใช้งานจริงไม่ได้เพราะหาไม่เจอหรือไม่รู้ว่าเชื่อถือได้แค่ไหน
- [x] องค์กรควรเลือกใช้ ETL หรือ ELT จากปัจจัยอะไรบ้างนอกเหนือจากขนาดข้อมูลและงบประมาณ cloud
  - **คำตอบ:** ปัจจัยอื่นที่ควรพิจารณาได้แก่ (1) **ความสามารถทางเทคนิคของผู้ใช้ปลายทาง** — ถ้า end user ส่วนใหญ่ไม่ถนัดเขียนโค้ดหรือ SQL การทำ ETL ที่เตรียมข้อมูลสำเร็จรูปไว้ให้อาจเหมาะกว่า ELT ที่ต้องการให้ user มา transform เอง (2) **ข้อกำหนดด้าน compliance/security** — ข้อมูลที่มีความอ่อนไหวสูง (เช่น PII, ข้อมูลสุขภาพ) อาจจำเป็นต้อง mask หรือกรองออกก่อนโหลดเข้าสู่ระบบ (เหมาะกับ ETL ที่ transform ก่อน load) มากกว่าปล่อย raw data เข้า data lake แบบ ELT (3) **ความถี่และรูปแบบการเปลี่ยนแปลงของ business logic** — ถ้า transformation logic เปลี่ยนบ่อยและหลากหลายตามแต่ละทีม ELT จะยืดหยุ่นกว่า แต่ถ้า logic ค่อนข้างคงที่และต้องควบคุมคุณภาพอย่างเข้มงวด ETL จะเหมาะกว่า (4) **ระบบปลายทางที่มีอยู่เดิม** — ถ้าองค์กรมี data warehouse/legacy system ที่ยังไม่รองรับการ transform ขนาดใหญ่ในตัว การทำ ETL ก่อนโหลดอาจจำเป็น และ (5) **ทักษะของทีม data engineering** — ทีมที่ถนัด SQL และเครื่องมือ in-warehouse transformation (เช่น dbt) จะทำ ELT ได้คล่องกว่า
- [x] asynchronous ในบริบทของ ELT extraction หมายถึงอะไร
  - **คำตอบ:** หมายถึงการดึงข้อมูลจากหลายแหล่งโดยไม่ต้องรอให้แหล่งข้อมูลหนึ่งเสร็จสิ้นก่อนจึงจะเริ่มดึงจากแหล่งถัดไป คือไม่ทำงานแบบเรียงลำดับ (sequential) ที่ต้อง extract แหล่งที่ 1 ให้เสร็จก่อนค่อยไปแหล่งที่ 2, 3, ... เหตุผลที่ ELT เน้นแบบ asynchronous เพราะแหล่งข้อมูลมักกระจายอยู่ทั่วโลก (highly distributed) และมีความเร็ว/availability ไม่เท่ากัน ถ้ารอทีละแหล่งจะช้ามาก อีกทั้งข้อมูลบางส่วนอาจเป็น streaming data ที่ไหลเข้ามาต่อเนื่องอยู่แล้วไม่มี "จุดจบ" ให้รอ การดึงแบบขนาน (parallel/concurrent) จึงช่วยลด bottleneck ของการย้ายข้อมูลซึ่งมักเป็นคอขวดมากกว่าการประมวลผล ต่างจากระบบแบบ synchronous ที่ต้องรอ response ก่อนไปขั้นตอนถัดไป

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
