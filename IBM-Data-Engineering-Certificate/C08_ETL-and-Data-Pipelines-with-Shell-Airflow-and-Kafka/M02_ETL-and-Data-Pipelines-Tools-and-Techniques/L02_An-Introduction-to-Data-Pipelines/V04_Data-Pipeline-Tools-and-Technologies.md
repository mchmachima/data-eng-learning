# Data Pipeline Tools and Technologies

`Tags: data-pipeline, ETL, ELT, streaming, Airflow, Pandas, tools`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M02 ETL and Data Pipelines: Tools and Techniques |
| **Lesson**        | L02 An Introduction to Data Pipelines     |
| **Date studied**  | 2026-09-24                                |

---

## Table of Contents

- [Overview](#overview)
- [Features of Enterprise ETL and ELT Tools](#features-of-enterprise-etl-and-elt-tools)
- [Python and Pandas](#python-and-pandas)
- [Open-Source Pipeline Tools](#open-source-pipeline-tools)
- [Enterprise Pipeline Tools](#enterprise-pipeline-tools)
- [Streaming Pipeline Tools](#streaming-pipeline-tools)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ไล่ดูเครื่องมือและเทคโนโลยีสำหรับสร้าง data pipeline ทั้งแบบ open source และ commercial รวมถึง cloud service โดยแบ่งเป็นเครื่องมือ ETL/ELT และเครื่องมือ streaming เพื่อให้รู้ว่าแต่ละเครื่องมือเด่นด้านไหนและรองรับ workflow แบบใด

---

## Features of Enterprise ETL and ELT Tools

เครื่องมือ ETL/ELT ระดับ enterprise สมัยใหม่โดยทั่วไปมีฟีเจอร์ดังนี้

- สร้าง data pipeline อัตโนมัติเต็มรูปแบบ ตั้งแต่ extract จนถึง load ที่ปลายทาง
- ใช้งานง่าย มี rule recommendation สำหรับ extract, transform, load และบางเครื่องมือ crawl ข้อมูลให้ด้วย
- drag-and-drop GUI สำหรับกำหนด rule และ flow ของ pipeline หรือเรียกว่า **No-Code ETL**
- รองรับและช่วยเหลือ transformation ที่ซับซ้อน เช่น การดำเนินการกับ string, การคำนวณ และการ merge ข้อมูล
- security และ compliance โดยเข้ารหัสข้อมูลทั้งระหว่างส่ง (in transit) และตอนจัดเก็บ (at rest) และผ่านการรับรองตามมาตรฐานอุตสาหกรรมและกฎหมาย เช่น HIPAA และ GDPR

---

## Python and Pandas

Python ร่วมกับ library Pandas เป็นสภาพแวดล้อมที่ได้รับความนิยมและยืดหยุ่นมากสำหรับสร้าง data pipeline Pandas ใช้โครงสร้างข้อมูลที่เรียกว่า **data frame** จัดการข้อมูลตารางแบบ Excel หรือ CSV เหมาะกับการทำ prototype ETL pipeline และ exploratory data analysis

ข้อจำกัดคือขยายไป big data ได้ยาก เพราะการจัดการ data frame ต้องทำใน memory ทางออกมีสองทาง

- ใช้ library ที่มี data frame API คล้ายกัน เช่น Dask, Vaex และ Apache Spark เพื่อ scale ไปสู่ big data
- พิจารณาทางเลือกแบบ SQL เช่น PostgreSQL แทน data frame API เพื่อรองรับการ scale

---

## Open-Source Pipeline Tools

**Apache Airflow** เป็นแพลตฟอร์ม data pipeline แบบ open source ที่เขียนด้วย Python และใช้แนวคิด configuration as code เดิม Airbnb เป็นผู้สร้างและเปิดเป็น open source เพื่อ author, schedule และ monitor workflow แบบ programmatic ออกแบบให้ scale ได้ รองรับ parallel compute node จำนวนเท่าใดก็ได้ และเชื่อมต่อกับ cloud หลัก ๆ ได้ ทั้ง AWS, IBM, Google Cloud และ Microsoft Azure

**Talend Open Studio** เป็นแพลตฟอร์มพัฒนาและ deploy data pipeline แบบ open source

- รองรับ big data migration, data warehousing และ profiling พร้อมความสามารถด้าน collaboration, monitoring และ scheduling
- มี drag-and-drop GUI สำหรับสร้าง ETL pipeline โดยไม่ต้องเขียนโค้ดเอง เพราะระบบสร้างโค้ด Java ให้อัตโนมัติ
- เชื่อมต่อกับแหล่งข้อมูลได้หลากหลาย เช่น Google Sheets, RDBMS, IBM DB2 และ Oracle

---

## Enterprise Pipeline Tools

| เครื่องมือ | รองรับ | จุดเด่น |
| --- | --- | --- |
| AWS Glue | ETL (fully managed service) | สแกน (crawl) แหล่งข้อมูลเพื่อค้นหา format และแนะนำ schema สร้างและรัน ETL job ผ่าน AWS console ได้เร็ว |
| Panoply | ELT | เชื่อมต่อและ integrate ข้อมูลโดยไม่ต้องเขียนโค้ด มี SQL สร้าง view ของข้อมูล เชื่อมกับ BI tool เช่น Tableau และ Power BI |
| Alteryx | ETL/ELT | self-service data analytics platform มีหลายผลิตภัณฑ์ drag-and-drop ETL ในตัว ไม่ต้องรู้ SQL หรือเขียนโปรแกรม |
| IBM InfoSphere DataStage | ETL และ ELT | ส่วน data integration ของ IBM InfoSphere Information Server มี drag-and-drop framework ใช้ parallel processing และ enterprise connectivity จึง scale ได้ |

---

## Streaming Pipeline Tools

**IBM Streams** เป็นเทคโนโลยี streaming pipeline สำหรับสร้างแอปวิเคราะห์ข้อมูลแบบ real time ด้วย Streams Processing Language (SPL) หรือ Java, Python, C++

- ผสานข้อมูลที่กำลังเคลื่อนที่ (data in motion) กับข้อมูลที่เก็บอยู่ (data at rest) เพื่อให้ได้ continuous intelligence แบบ real time
- ขับเคลื่อน stream analytics service ที่ ingest และวิเคราะห์ได้หลายล้าน event ต่อวินาทีด้วย latency ระดับต่ำกว่ามิลลิวินาที
- มาพร้อม IBM Stream Flows ซึ่งลาก operator วางบน canvas และปรับ parameter ผ่าน settings panel ที่มีให้ได้

เทคโนโลยี stream processing อื่นที่ควรพิจารณา ได้แก่ Apache Storm, SQLstream, Apache Samza, Apache Spark, Azure Stream Analytics และ Apache Kafka

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| No-Code ETL | การสร้าง ETL pipeline ผ่าน drag-and-drop GUI โดยไม่ต้องเขียนโค้ด |
| Pandas | Python library ยอดนิยมสำหรับจัดการข้อมูลตาราง เหมาะกับ prototype ETL และ exploratory data analysis แต่ scale ไป big data ได้ยากเพราะทำงานใน memory |
| Data Frame | โครงสร้างข้อมูลแบบตารางของ Pandas สำหรับข้อมูลสไตล์ Excel หรือ CSV |
| Dask | library ที่มี data frame API คล้าย Pandas ช่วย scale ไปสู่ big data |
| Vaex | library ที่มี data frame API คล้าย Pandas ช่วย scale ไปสู่ big data |
| Apache Airflow (open-source pipeline platform) | แพลตฟอร์ม configuration as code แบบ open source เขียนด้วย Python สร้างโดย Airbnb เพื่อ author, schedule และ monitor workflow scale ได้และเชื่อมต่อ cloud หลักได้ |
| Talend Open Studio | แพลตฟอร์มพัฒนา data pipeline แบบ open source มี drag-and-drop GUI และสร้างโค้ด Java ให้อัตโนมัติ |
| AWS Glue | บริการ ETL แบบ fully managed ของ AWS ที่ crawl แหล่งข้อมูลและแนะนำ schema |
| Panoply | เครื่องมือ enterprise ที่เน้น ELT เชื่อมต่อข้อมูลโดยไม่ต้องเขียนโค้ดและมี SQL สร้าง view |
| Alteryx | แพลตฟอร์ม self-service data analytics เชิงพาณิชย์ที่มีเครื่องมือ ETL แบบ drag-and-drop ไม่ต้องเขียนโค้ด |
| IBM InfoSphere DataStage | เครื่องมือ data integration ของ IBM สำหรับออกแบบและรัน ETL และ ELT pipeline ใช้ parallel processing |
| IBM Streams | เทคโนโลยี streaming pipeline ของ IBM สำหรับแอปวิเคราะห์แบบ real time ด้วย SPL, Java, Python หรือ C++ |
| SPL (Streams Processing Language) | ภาษาที่ใช้เขียนแอปพลิเคชันบน IBM Streams |
| Data in Motion / Data at Rest | ข้อมูลที่กำลังไหลผ่านระบบ เทียบกับข้อมูลที่จัดเก็บอยู่ IBM Streams ผสานสองแบบนี้เพื่อให้ได้ continuous intelligence |

---

## ❓ My Questions & Gaps

- [ ] Airflow, Talend Open Studio และ AWS Glue ต่างกันอย่างไรในแง่ orchestration เทียบกับ transformation เลือกใช้อย่างไรตามลักษณะงาน
- [ ] data frame ใน Pandas ขนาดใหญ่แค่ไหนจึงเริ่มเกิดปัญหา memory และควรย้ายไป Dask, Vaex หรือ Spark เมื่อไร
- [ ] เครื่องมือ streaming เช่น Kafka, Storm, Samza และ IBM Streams ต่างกันอย่างไรในบทบาทและจุดแข็ง

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
