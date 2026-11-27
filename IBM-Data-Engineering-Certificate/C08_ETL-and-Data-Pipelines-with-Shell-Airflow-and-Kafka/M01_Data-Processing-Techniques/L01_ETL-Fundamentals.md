# ETL Fundamentals

`Tags: ETL, data-pipeline, data-engineering`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L01 ETL Fundamentals                      |
| **Date studied**  | 2026-09-17                                |

---

## Table of Contents

- [Overview](#overview)
- [What is an ETL Process](#what-is-an-etl-process)
- [Extraction](#extraction)
- [Transformation](#transformation)
- [Loading](#loading)
- [Use Cases for ETL](#use-cases-for-etl)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้แนะนำแนวคิดพื้นฐานของ ETL (Extract, Transform, Load) ซึ่งเป็น methodology หลักในการสร้าง data pipeline สำหรับเตรียมข้อมูลไปใช้ใน analytics environment เช่น data warehouse หรือ data mart เนื้อหาครอบคลุมความหมายของแต่ละขั้นตอน (extract, transform, load) พร้อมตัวอย่างวิธีการที่ใช้จริง และปิดท้ายด้วย use case ต่าง ๆ ที่ ETL ถูกนำไปใช้งานในองค์กร

---

## What is an ETL Process

ETL ย่อมาจาก Extract, Transform, และ Load เป็น automated data pipeline engineering methodology ที่ใช้รวบรวมและเตรียมข้อมูลจากหลายแหล่ง (multiple sources) ให้อยู่ในรูปแบบหรือโครงสร้างเดียวกัน (unified format) ก่อนโหลดเข้าสู่ปลายทางใหม่ เช่น data warehouse หรือ data mart

```mermaid
flowchart LR
    A[Extract<br/>อ่านข้อมูลจากแหล่งต่าง ๆ] --> B[Transform<br/>แปลงข้อมูลให้เหมาะกับปลายทาง]
    B --> C[Load<br/>เขียนข้อมูลเข้าสู่ปลายทางใหม่]
```

---

## Extraction

การ extract คือการตั้งค่าให้เข้าถึงข้อมูลและอ่านข้อมูลนั้นเข้าสู่ application โดยปกติเป็นกระบวนการอัตโนมัติ วิธีที่พบบ่อยได้แก่

- **Web scraping** — ดึงข้อมูลจากหน้าเว็บโดยใช้ application เช่น Python หรือ R เพื่อ parse HTML code
- **APIs** — เชื่อมต่อและ query ข้อมูลแบบ programmatic

แหล่งข้อมูลอาจเป็นแบบ static (เช่น data archive) ซึ่งขั้นตอน extraction จะเป็นส่วนหนึ่งของ batch process หรืออาจเป็นข้อมูลที่ streaming แบบ live จากหลายที่พร้อมกัน เช่น ข้อมูลจากสถานีตรวจอากาศ, social networking feeds, และ IoT devices

---

## Transformation

Data transformation หรือที่เรียกว่า data wrangling คือการประมวลผลข้อมูลให้สอดคล้องกับข้อกำหนดของทั้งระบบปลายทางและ use case ที่ต้องการใช้ข้อมูลนั้น กระบวนการ transformation มีได้หลายรูปแบบ

| Process | คำอธิบาย |
| --- | --- |
| Cleaning | แก้ไขข้อผิดพลาดหรือค่าที่ขาดหาย (missing values) |
| Filtering | เลือกเฉพาะข้อมูลที่จำเป็นต้องใช้ |
| Joining disparate data sources | รวมข้อมูลจากหลายแหล่งที่เกี่ยวข้องกันเข้าด้วยกัน |
| Feature engineering | สร้างตัวชี้วัด เช่น KPI สำหรับ dashboard หรือ machine learning |
| Formatting and data typing | ปรับ format และ data type ให้ compatible กับปลายทาง |

---

## Loading

Data loading คือการเขียนข้อมูลไปยัง destination environment ใหม่ เช่น database, data warehouse, หรือ data mart เป้าหมายหลักคือทำให้ข้อมูลพร้อมสำหรับการ ingest โดย analytics application เพื่อให้ end user ได้ประโยชน์จากข้อมูลนั้น เช่นผ่าน dashboard, report, หรือ advanced analytics อย่าง forecasting และ classification

---

## Use Cases for ETL

ETL pipeline ถูกนำไปใช้ในหลายสถานการณ์

- **Digitizing analog data** — ข้อมูลจำนวนมากยังอยู่ในรูปแบบ analog เช่นเอกสารกระดาษ, รูปภาพ, ภาพประกอบ, เทปเสียง/วิดีโอ analog การแปลงข้อมูลเหล่านี้ให้เป็น digital ต้องผ่าน extraction ด้วยการ scan, transform จาก analog เป็น digital, และ load เข้าสู่ repository
- **OLTP to OLAP** — ระบบ Online Transaction Processing (OLTP) ไม่ได้เก็บข้อมูลย้อนหลัง (historical data) ดังนั้น ETL จึงถูกใช้เพื่อดึงประวัติ transaction และเตรียมข้อมูลสำหรับวิเคราะห์ต่อใน Online Analytical Processing (OLAP) system
- **Feature/KPI engineering** — เตรียมข้อมูลสำหรับ dashboard ที่ใช้โดยฝ่าย operations, sales, marketing, ลูกค้า, และผู้บริหาร
- **Machine learning** — training และ deploy ML model เพื่อการพยากรณ์และช่วยตัดสินใจ (augmented decision-making)

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| ETL | Extract, Transform, Load — automated data pipeline methodology สำหรับเตรียมข้อมูลไปใช้ใน analytics environment |
| Extraction | ขั้นตอนการเข้าถึงและอ่านข้อมูลจากแหล่งต่าง ๆ เข้าสู่ application |
| Transformation (Data wrangling) | ขั้นตอนประมวลผลข้อมูลให้สอดคล้องกับปลายทางและ use case |
| Loading | ขั้นตอนเขียนข้อมูลที่แปลงแล้วเข้าสู่ destination environment ใหม่ |
| Data mart | พื้นที่จัดเก็บข้อมูลย่อยที่โฟกัสเฉพาะกลุ่มผู้ใช้หรือหัวข้อใดหัวข้อหนึ่ง |
| Data warehouse | ระบบจัดเก็บข้อมูลรวมศูนย์สำหรับการวิเคราะห์ |
| Web scraping | การดึงข้อมูลจากหน้าเว็บโดย parse HTML code |
| API | ช่องทางเชื่อมต่อโปรแกรมเพื่อเข้าถึงและ query ข้อมูล |
| Batch process | กระบวนการประมวลผลข้อมูลเป็นชุดตามรอบเวลา ไม่ใช่แบบ real-time |
| Streaming data | ข้อมูลที่ไหลเข้ามาแบบต่อเนื่อง (live) จากหลายแหล่งพร้อมกัน |
| Feature engineering | การสร้างตัวแปรหรือ KPI ใหม่จากข้อมูลดิบเพื่อใช้ใน dashboard หรือ ML |
| OLTP (Online Transaction Processing) | ระบบที่จัดการ transaction แบบ real-time แต่ไม่เก็บข้อมูลย้อนหลัง |
| OLAP (Online Analytical Processing) | ระบบที่ออกแบบมาเพื่อวิเคราะห์ข้อมูลย้อนหลังเชิงลึก |

---

## ❓ My Questions & Gaps

- [ ] ความแตกต่างระหว่าง ETL กับ ELT (Extract, Load, Transform) คืออะไร และควรเลือกใช้แบบไหนในสถานการณ์ใด
- [ ] ในกรณีที่ข้อมูลเป็น streaming data การออกแบบ transformation step จะต่างจาก batch process อย่างไร
- [ ] เครื่องมือ (tool) ที่ใช้ทำ ETL จริงในอุตสาหกรรมมีอะไรบ้าง (เช่น Airflow, Kafka ที่จะเรียนใน module ถัดไป)

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
