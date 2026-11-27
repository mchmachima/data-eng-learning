# Batch vs Streaming Data

`Tags: data-pipeline, batch, streaming, micro-batch, lambda-architecture, latency`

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
- [Batch Data Pipelines](#batch-data-pipelines)
- [Streaming Data Pipelines](#streaming-data-pipelines)
- [Batch vs Streaming Trade-offs](#batch-vs-streaming-trade-offs)
- [Micro-batch Processing](#micro-batch-processing)
- [Lambda Architecture](#lambda-architecture)
- [Use Cases](#use-cases)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้เปรียบเทียบ data pipeline สองแบบหลักคือ batch และ streaming ว่าแต่ละแบบเหมาะกับงานแบบไหน จากนั้นแนะนำทางสายกลางอย่าง micro-batch และ Lambda architecture ที่ผสมข้อดีของทั้งสองแบบ การเลือกแบบที่เหมาะสมขึ้นอยู่กับ trade-off ระหว่างความแม่นยำของข้อมูลกับ latency ที่ยอมรับได้

---

## Batch Data Pipelines

batch pipeline ดึงข้อมูลและประมวลผลเป็นก้อนใหญ่ก้อนเดียว (one big unit) โดยมักรันเป็นรอบตามตารางเวลาคงที่ ห่างกันตั้งแต่ระดับชั่วโมงไปจนถึงหลายสัปดาห์ หรืออาจถูกกระตุ้นด้วย trigger เช่น เมื่อข้อมูลต้นทางมีขนาดถึงเกณฑ์ที่กำหนด

เหมาะกับงานที่ไม่ต้องพึ่งความสดใหม่ของข้อมูล และมักใช้เมื่อความแม่นยำสำคัญที่สุด อย่างไรก็ตามเทคโนโลยี streaming ที่ใช้ในงาน mission-critical กำลังพัฒนาจนแข่งขันได้อย่างรวดเร็ว

---

## Streaming Data Pipelines

streaming pipeline รับข้อมูลเป็น packet ทีละรายการอย่างรวดเร็วต่อเนื่อง เช่น ธุรกรรมบัตรเครดิตแต่ละรายการ หรือกิจกรรมบน social media ใช้เมื่อต้องการผลลัพธ์ด้วย latency ต่ำที่สุด หรือแทบเป็น real time โดยแต่ละ record หรือ event ถูกประมวลผลทันทีที่เกิดขึ้น

- event stream สามารถ append ลง storage เพื่อสะสมเป็นประวัติไว้ใช้ภายหลังได้
- ผู้ใช้ รวมถึงระบบซอฟต์แวร์อื่น สามารถ publish (เขียน) และ subscribe (อ่าน) event stream ได้

---

## Batch vs Streaming Trade-offs

| ประเด็น | Batch | Streaming |
| --- | --- | --- |
| หน่วยการประมวลผล | ข้อมูลทั้งชุดเป็นก้อนเดียว | record/event ทีละรายการ |
| เวลารัน | ตามตารางเวลา (ชั่วโมง–สัปดาห์) หรือ trigger | ต่อเนื่องทันทีที่ข้อมูลเข้ามา |
| Latency | สูง | ต่ำ (near real time) |
| ความแม่นยำ | สูง เพราะมีเวลา clean ข้อมูลก่อน | ต้องยอมรับ fault ได้มากขึ้นเมื่อต้องการ latency ต่ำ |
| เหมาะเมื่อ | ไม่ต้องการข้อมูลล่าสุด | ต้องการข้อมูลล่าสุดทันที |

ความต่างของ use case ทั้งสองแบบสรุปได้ที่ trade-off ระหว่างความแม่นยำกับ latency: batch clean ข้อมูลได้ จึงได้ผลลัพธ์คุณภาพสูงกว่าแต่ latency เพิ่มขึ้น ส่วนถ้าต้องการ latency ต่ำ ก็ต้องยอมรับ fault ได้มากขึ้น

---

## Micro-batch Processing

ลดขนาดของแต่ละ batch และเพิ่มความถี่ในการ refresh จะได้การประมวลผลแบบใกล้ real time (near real-time) นอกจากนี้ micro-batch ยังช่วยทำ load balancing ทำให้ latency โดยรวมต่ำลง และมีประโยชน์เมื่อ transformation ต้องการข้อมูลเพียงช่วงเวลาสั้น ๆ

---

## Lambda Architecture

Lambda architecture เป็น hybrid architecture ที่ออกแบบมาเพื่อรับมือ big data โดยผสม batch และ streaming เข้าด้วยกัน

```mermaid
flowchart LR
    H[Historical data] --> B[Batch layer]
    R[Real-time data] --> S[Speed layer]
    B --> V[Serving layer]
    S --> V
```

- **Batch layer** รับข้อมูลในอดีตเป็น batch
- **Speed layer** รับข้อมูล real-time แบบ stream โดย stream นี้ใช้เติมช่วง latency gap ที่เกิดจากการประมวลผลใน batch layer
- **Serving layer** รวมผลจากสอง layer เข้าด้วยกัน

เลือกใช้เมื่อต้องการทั้งความแม่นยำและความเร็ว หรือเมื่อต้องเข้าถึงข้อมูลในอดีตแต่ความเร็วก็สำคัญด้วย ข้อเสียคือการออกแบบซับซ้อน

---

## Use Cases

| Batch pipeline | Streaming pipeline |
| --- | --- |
| periodic data backup และ transaction history loading | ดูหนัง ฟังเพลง หรือ podcast |
| ประมวลผลคำสั่งซื้อและ billing | social media feed และ sentiment analysis |
| data modeling บนข้อมูลที่เปลี่ยนช้า | fraud detection |
| sales forecasting ระยะกลาง–ยาว และ weather forecasting | user behavior analysis และ targeted advertising |
| วิเคราะห์ข้อมูลในอดีต | ซื้อขายหุ้น (stock market trading) |
| ประมวลผลภาพวินิจฉัยทางการแพทย์ | real-time product pricing และ recommender system |

use case แบบ streaming กำลังเพิ่มขึ้นอย่างต่อเนื่อง

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Batch Data Pipeline | pipeline ที่ดึงและประมวลผลข้อมูลเป็นก้อนใหญ่ตามตารางเวลาคงที่หรือ trigger เหมาะเมื่อความแม่นยำสำคัญหรือไม่ต้องการข้อมูลล่าสุด |
| Streaming Data Pipeline | pipeline ที่รับข้อมูลทีละ packet/event ต่อเนื่องและประมวลผลทันที เหมาะเมื่อต้องการผลลัพธ์ latency ต่ำแบบ real time |
| Event Stream | ลำดับของ event ที่ไหลเข้ามาต่อเนื่อง สามารถ publish/subscribe ได้ และ append ลง storage เพื่อเก็บเป็นประวัติ |
| Micro-batch Processing | การลดขนาด batch และเพิ่มความถี่ในการ refresh เพื่อจำลองการประมวลผลแบบใกล้ real time |
| Lambda Architecture | hybrid architecture สำหรับ big data ที่ผสม batch และ streaming ผ่าน batch layer, speed layer และ serving layer แลกกับความซับซ้อนของการออกแบบ |
| Batch Layer | layer ใน Lambda architecture ที่รับข้อมูลในอดีตเป็น batch |
| Speed Layer | layer ใน Lambda architecture ที่รับข้อมูล real-time แบบ stream เพื่อเติมช่วง latency gap ของ batch layer |
| Serving Layer | layer ใน Lambda architecture ที่รวมผลจาก batch layer และ speed layer เข้าด้วยกัน |

---

## ❓ My Questions & Gaps

- [ ] Lambda architecture ต้องดูแล logic การประมวลผลสองชุด (batch และ stream) ทำให้ผลลัพธ์จากสอง layer ไม่ตรงกันได้หรือไม่ และแก้อย่างไร
- [ ] micro-batch ต่างจาก streaming จริงอย่างไรในแง่ latency และ delivery guarantee (เช่น Spark Structured Streaming เทียบกับ Kafka)
- [ ] batch size เล็กแค่ไหนจึงเรียกว่า micro-batch และต้นทุนของการรันถี่ขึ้นเพิ่มขึ้นเท่าใด

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
