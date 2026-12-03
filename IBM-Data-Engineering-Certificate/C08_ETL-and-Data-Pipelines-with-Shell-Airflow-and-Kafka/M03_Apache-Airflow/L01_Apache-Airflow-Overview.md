# Apache Airflow Overview

`Tags: Airflow, DAG, orchestration, workflow, data-pipeline`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M03 Apache Airflow                        |
| **Lesson**        | L01 Apache Airflow Overview               |
| **Date studied**  | 2026-12-02                                |

---

## Table of Contents

- [Overview](#overview)
- [What Is Apache Airflow](#what-is-apache-airflow)
- [Airflow Architecture](#airflow-architecture)
- [Task State Lifecycle](#task-state-lifecycle)
- [Main Features](#main-features)
- [Four Main Principles](#four-main-principles)
- [Use Cases](#use-cases)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้แนะนำ Apache Airflow ในฐานะแพลตฟอร์มสำหรับ author, schedule และ monitor workflow ด้วยโค้ด การเข้าใจองค์ประกอบหลักและวงจรสถานะของ task เป็นพื้นฐานก่อนเริ่มเขียนและ debug data pipeline บน Airflow

---

## What Is Apache Airflow

Apache Airflow เป็นเครื่องมือ **workflow orchestration** แบบ open source ที่มี community คอยสนับสนุนอย่างต่อเนื่อง ใช้สร้างและรัน workflow เช่น batch data pipeline

Airflow แทน workflow ด้วย **DAG (Directed Acyclic Graph)** ซึ่งประกอบด้วย task ที่จัดเรียงตามลำดับการทำงานที่กำหนดไว้ ตัว task เป็นสิ่งที่บอกว่าต้องทำอะไร ใน DAG ตัวอย่างของวิดีโอมี task ดังนี้

- ingest ข้อมูล
- วิเคราะห์ข้อมูล
- บันทึกข้อมูล
- สร้าง report
- trigger ระบบอื่น เช่น ส่ง email แจ้ง error

> **ข้อควรจำ:** Airflow เป็น workflow manager ไม่ใช่โซลูชันสำหรับ event streaming หรือ data streaming

---

## Airflow Architecture

องค์ประกอบพื้นฐานของ Airflow (แบบย่อ) มีดังนี้

| องค์ประกอบ | หน้าที่ |
| --- | --- |
| Scheduler | trigger workflow ที่ตั้งเวลาไว้ และส่ง task ของแต่ละ workflow ให้ executor |
| Executor | จัดการการรัน task โดยมอบหมายให้ worker |
| Worker | เป็นตัวรัน task จริง |
| Web Server | ให้ graphical UI สำหรับตรวจสอบ, trigger และ debug DAG กับ task |
| DAG Directory | เก็บไฟล์ DAG ทั้งหมดให้ scheduler, executor และ worker เข้าถึงได้ |
| Metadata Database | เก็บสถานะของ DAG และ task ให้ scheduler, executor และ web server ใช้ |

ในแผนภาพของวิดีโอ Metadata Database เชื่อมอยู่กับ Scheduler ส่วน Web Server รับการใช้งานจาก User Interface และเชื่อมไปยัง Scheduler, Executor และ Workers ขณะที่ Executor ส่งงานให้ Workers และเชื่อมไปยัง DAG Directory

```mermaid
flowchart TB
    DB[(Metadata Database)] --- S[Scheduler]
    S <--- J(( ))
    J ---> E[Executor]
    J --> W[[Workers]]
    E --> W
    E --> DIR[[DAG Directory]]
    WS[Web Server] --- J
    UI[User Interface] --> WS
```

---

## Task State Lifecycle

ตลอดอายุการทำงาน Airflow จะกำหนดสถานะ (state) ให้ task ดังนี้

| State | ความหมาย |
| --- | --- |
| No status | task ยังไม่ถูกส่งเข้า queue เพื่อรัน |
| Scheduled | scheduler ตรวจแล้วว่า dependency ของ task ครบ และกำหนดให้รัน |
| Queued | task ถูกมอบให้ executor แล้ว และรอ worker ว่าง |
| Running | worker กำลังรัน task |
| Success | task เสร็จสมบูรณ์โดยไม่พบ error |
| Failed | task ทำไม่สำเร็จเพราะเกิด error |
| Up for retry | task จะถูกตั้งเวลารันใหม่ตามค่า retry ที่กำหนด |
| Upstream failed | task ที่อยู่ upstream (ก่อนหน้า) ล้มเหลว |
| Removed | task หายไปจาก DAG หลังจาก run เริ่มไปแล้ว |

เส้นทางในอุดมคติคือ no status → scheduled → queued → running → success

แผนภาพด้านล่างแสดงทั้ง component (กล่องสี่เหลี่ยม) และ task state (กล่องมน) โดย Scheduler กำหนดให้ task เป็น Scheduled, Removed หรือ Upstream failed จากนั้น task ที่ Scheduled จะผ่าน Executor เป็น Queued แล้วผ่าน Worker เป็น Running ซึ่งจบที่ Success หรือ Failed ส่วน task ที่ Failed อาจเข้าสู่ Up for retry (เส้นประ คือ transition ทางเลือก) แล้ววนกลับไปเป็น Scheduled

```mermaid
flowchart LR
    N([No status]) -.-> SCH[Scheduler]
    SCH --> S([Scheduled])
    SCH --> RM([Removed])
    SCH --> UF([Upstream failed])
    S --> E[Executor]
    E --> Q([Queued])
    Q --> W[Worker]
    W --> R([Running])
    R --> OK([Success])
    R --> F([Failed])
    F -.-> U([Up for retry])
    U --> S
```

---

## Main Features

ฟีเจอร์และข้อดีหลัก 5 ข้อของ Airflow

| Feature | รายละเอียด |
| --- | --- |
| Pure Python | สร้าง workflow ด้วย Python มาตรฐาน จึงยืดหยุ่นเต็มที่ในการสร้าง data pipeline |
| Useful UI | web app สำหรับ monitor, schedule, สั่งรันเอง และจัดการ workflow โดยเห็นสถานะของ task อย่างละเอียด |
| Integration | มี integration แบบ plug-and-play จำนวนมาก เช่น IBM Databand ที่ช่วยทำ continuous observability และ monitoring |
| Easy to Use | ผู้ที่รู้ Python สร้างและ deploy workflow ได้ง่าย pipeline รวม task จาก operator และ sensor หลายแบบได้โดยไม่จำกัดขอบเขต |
| Open Source | แบ่งปันการปรับปรุงได้ด้วยการเปิด pull request และมี community ผู้ใช้ที่แชร์ประสบการณ์กัน |

---

## Four Main Principles

pipeline ของ Airflow สร้างบนหลักการ 4 ข้อ

| Principle | ความหมาย |
| --- | --- |
| Scalable | สถาปัตยกรรมแบบ modular และใช้ message queue เพื่อ orchestrate worker จำนวนเท่าใดก็ได้ |
| Dynamic | pipeline กำหนดด้วย Python จึง generate pipeline แบบ dynamic ได้ และมีหลาย task ทำงานพร้อมกันได้ |
| Extensible | กำหนด operator เองและขยาย library ให้เหมาะกับ environment ของตัวเองได้ |
| Lean | pipeline กระชับและชัดเจน (explicit) มี parameterization ในแกนหลักผ่าน Jinja templating engine |

---

## Use Cases

การกำหนดและจัดระเบียบ dependency ของ machine learning pipeline เป็นหนึ่งใน use case ที่พบบ่อยของ Airflow ส่วนตัวอย่างบริษัทที่ใช้งานมีดังนี้

| บริษัท | การใช้งาน |
| --- | --- |
| Adobe (Experience Platform) | เขียน custom operator ผ่าน plugin interface และให้ Airflow จัดการ scheduling กับ dependency ทั้งหมด ทีมจึงโฟกัสที่ business use case ได้ |
| Adyen | ต่อยอดจาก operator และ sensor ที่มีอยู่ เพื่อให้เขียน ETL DAG ได้ง่ายที่สุด |
| Big Fish | ควบคุม workflow แบบ programmatic และใช้ web UI monitor task |
| Walmart | ทำ data processing อัตโนมัติ เช่น extract ข้อมูลจาก database และ load เข้า data warehouse |

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Apache Airflow | แพลตฟอร์ม open source สำหรับ author, schedule และ monitor workflow ด้วยโค้ด |
| Workflow | ชุดของ task ที่ทำงานตามลำดับ เช่น batch data pipeline ใน Airflow แทนด้วย DAG |
| Workflow Orchestration | การจัดการลำดับ การตั้งเวลา และ dependency ของ task ใน workflow |
| DAG (Directed Acyclic Graph) | กราฟมีทิศทางและไม่มี cycle ใช้แทน workflow ที่ประกอบด้วย task ตามลำดับการทำงาน |
| Task (Airflow) | หน่วยงานใน DAG ที่กำหนดว่าต้องทำอะไร |
| Scheduler (Airflow) | องค์ประกอบที่ trigger workflow ตามเวลาและส่ง task ให้ executor |
| Executor (Airflow) | องค์ประกอบที่จัดการการรัน task โดยมอบหมายให้ worker |
| Worker (Airflow) | ตัวที่รัน task ที่ executor มอบหมายให้ |
| Web Server (Airflow) | องค์ประกอบที่ให้ graphical UI สำหรับตรวจสอบ, trigger และ debug DAG |
| DAG Directory | ที่เก็บไฟล์ DAG ทั้งหมดให้องค์ประกอบของ Airflow เข้าถึง |
| Metadata Database (Airflow) | database ที่เก็บสถานะของ DAG และ task |
| Task State | สถานะของ task ในแต่ละช่วงของ lifecycle เช่น scheduled, queued, running, success |
| Upstream Task | task ที่อยู่ก่อนหน้าใน DAG ซึ่ง task ถัดไปพึ่งพา |
| Operator (Airflow) | template สำหรับกำหนด task ใน Airflow สามารถเขียนเองเพิ่มได้ |
| Sensor (Airflow) | ส่วนประกอบที่ใช้สร้าง task ร่วมกับ operator โดยทั่วไปใช้รอให้เงื่อนไขหรือ event เกิดขึ้นก่อนทำงานต่อ |
| Plugin | ส่วนเสริมที่เพิ่มความสามารถให้กับโปรแกรม เช่น plugin interface ของ Airflow สำหรับเขียน custom operator |
| IBM Databand | เครื่องมือของ IBM ที่ integrate กับ Airflow เพื่อทำ continuous observability และ monitoring |
| Open-source | ซอฟต์แวร์ที่เปิด source code ให้ทุกคนดูและร่วมพัฒนาได้ |
| Pull Request | คำขอให้นำการแก้ไขโค้ดของเราไปรวมเข้ากับโปรเจกต์ |
| Message Queue | คิวสำหรับส่งข้อความระหว่างองค์ประกอบของระบบ Airflow ใช้เพื่อ orchestrate worker จำนวนมาก |
| Dynamic Pipeline Generation | การสร้าง pipeline ด้วยโค้ด Python แบบ dynamic |
| Jinja | templating engine ของ Python ที่ Airflow ใช้ทำ parameterization |
| Parameterization | การส่งค่าตัวแปรเข้าไปใน pipeline แทนการเขียนค่าตายตัว |

---

## ❓ My Questions & Gaps

- [ ] Executor ของ Airflow มีกี่แบบ (เช่น LocalExecutor, CeleryExecutor, KubernetesExecutor) และแต่ละแบบใช้ message queue ต่างกันอย่างไร
- [ ] Operator กับ Sensor ต่างกันอย่างไรในทางปฏิบัติ
- [ ] ค่า retry ของ task กำหนดที่ไหน และเมื่อ retry ครบแล้วยังไม่สำเร็จจะเกิดอะไรกับ task ที่อยู่ downstream
- [ ] ถ้า Airflow ไม่ใช่ streaming solution จะใช้ร่วมกับเครื่องมืออย่าง Apache Kafka อย่างไร

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
