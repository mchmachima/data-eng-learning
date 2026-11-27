# Comparing ETL and ELT

`Tags: ETL, ELT, data-pipeline, self-service-analytics`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L03 Comparing ETL and ELT                 |
| **Date studied**  | 2026-09-17                                |

---

## Table of Contents

- [Overview](#overview)
- [Key Differences Between ETL and ELT](#key-differences-between-etl-and-elt)
- [ELT as an Evolution of ETL](#elt-as-an-evolution-of-etl)
- [The Shift from ETL to ELT](#the-shift-from-etl-to-elt)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้เปรียบเทียบ ETL กับ ELT โดยตรงในมิติต่าง ๆ เช่น ตำแหน่งที่เกิด transformation, ความยืดหยุ่น, การรองรับ big data และ time-to-insight พร้อมอธิบายว่า ELT เป็นวิวัฒนาการตามธรรมชาติของ ETL ผ่านแนวคิด staging area และปิดท้ายด้วยเทรนด์การเปลี่ยนผ่านจาก ETL ไปสู่ ELT ในอุตสาหกรรม โดยชี้ว่า ETL แบบดั้งเดิมก็ยังมีที่ทางของมันอยู่ ไม่ได้หายไปไหน

---

## Key Differences Between ETL and ELT

| มิติ | ETL | ELT |
| --- | --- | --- |
| ตำแหน่งที่เกิด transformation | เกิดภายใน data pipeline ก่อนถึงปลายทาง | แยกออกจาก pipeline (decoupled) เกิดที่ปลายทางตามต้องการ |
| ความยืดหยุ่น | fixed process ออกแบบมาเพื่อ function เฉพาะอย่าง | ยืดหยุ่น รองรับ self-serve analytics |
| การรองรับ big data | รองรับข้อมูล structured relational เป็นหลัก ใช้ on-premises computing ทำให้ scalability เป็นปัญหา | รองรับทั้งข้อมูล structured และ unstructured ใช้ scalability แบบ on-demand ของ cloud computing |
| Data discovery / time-to-insight | ต้องรอทีม development แก้ไข pipeline เมื่อมีความต้องการเปลี่ยนแปลง | end user เชื่อมต่อและทดลองกับ raw data ได้เอง สร้าง dashboard และรัน predictive model ได้ด้วยตัวเอง |

---

## ELT as an Evolution of ETL

ปัจจัยหนึ่งที่ขับเคลื่อนวิวัฒนาการจาก ETL ไปสู่ ELT คือความต้องการปล่อย raw data ให้กลุ่มผู้ใช้ในองค์กรที่กว้างขึ้น

ETL แบบดั้งเดิมมักมี intermediate storage facility ที่เรียกว่า **staging area** ซึ่งเป็นพื้นที่พักข้อมูลดิบที่ extract มาแล้ว สำหรับรันกระบวนการต่าง ๆ ก่อนที่ผลลัพธ์ที่ transform แล้วจะถูกโหลดเข้า data warehouse หรือ data mart

```mermaid
flowchart LR
    subgraph Traditional ETL
    A1[Extract] --> S[Staging Area<br/>private, siloed]
    S --> T1[Transform] --> L1[Load to<br/>Data Warehouse/Mart]
    end
```

แนวคิดนี้คล้ายกับกระบวนการ ELT มาก และ staging area ก็ตรงกับลักษณะของ **data lake** ซึ่งเป็น self-serve repository สมัยใหม่สำหรับเก็บและจัดการ raw data อย่างไรก็ตาม staging area แบบดั้งเดิมมักไม่ได้ถูกแชร์ทั่วทั้งบริษัท แต่เป็นพื้นที่ private/siloed ที่ใช้เฉพาะสำหรับพัฒนา, monitor และ performance tuning pipeline กับ transformation ที่อยู่ในนั้น

ด้วยเครื่องมือ analytics ที่ใช้งานง่ายและเชื่อมต่อได้สะดวกขึ้นเรื่อย ๆ raw data source จึงเข้าถึงได้ง่ายขึ้นสำหรับผู้ใช้ที่ไม่เชี่ยวชาญด้านเทคนิคมากนัก ส่งผลให้ paradigm กำลังเปลี่ยนไปสู่ **self-service data platform**

---

## The Shift from ETL to ELT

ETL แบบดั้งเดิมยังมี application มากมายและยังมีที่ทางของมันอยู่ ไม่ได้กำลังจะหายไปในเร็ว ๆ นี้ แต่มีเทรนด์ที่เอนเอียงไปทาง ELT สมัยใหม่มากกว่า ETL แบบดั้งเดิม โดยเทรนด์นี้ถูกขับเคลื่อนด้วย pain point ที่ ELT ช่วยแก้ได้ ได้แก่

- **Time-to-insight ที่ยาวนาน** ของ ETL แบบดั้งเดิม
- **ความท้าทายด้าน scalability** ที่มาพร้อมกับ big data
- **ลักษณะ siloed** ของข้อมูลแบบดั้งเดิม

ELT มีความยืดหยุ่นมากกว่า ETL ทำให้ end user ทำ ad-hoc self-service data analytics แบบ real-time ได้ด้วยตัวเอง

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Staging Area | intermediate storage facility ของ ETL แบบดั้งเดิม ใช้พักข้อมูลดิบที่ extract มาแล้วก่อนนำไป transform และ load มักเป็นพื้นที่ private/siloed เฉพาะทีม pipeline |
| Self-Service Data Platform | แนวทางที่ end user เข้าถึงและวิเคราะห์ raw data ได้ด้วยตัวเอง โดยไม่ต้องรอทีม development แก้ไข pipeline |
| Decoupled Transformation | การแยก transformation ออกจาก data pipeline หลัก ให้เกิดขึ้นที่ปลายทางแบบ ELT แทนที่จะเกิดใน pipeline แบบ ETL |
| Ad-hoc Analytics | การวิเคราะห์ข้อมูลที่ทำขึ้นตามความต้องการเฉพาะหน้า ไม่ได้วางแผนหรือกำหนดไว้ล่วงหน้า |
| Time-to-insight | ระยะเวลาตั้งแต่มีข้อมูลจนถึงได้ insight ที่ใช้งานได้จริง |

---

## ❓ My Questions & Gaps

- [ ] staging area กับ data lake ต่างกันแค่เรื่อง "แชร์ทั่วบริษัทหรือไม่" เท่านั้นหรือมีความต่างเชิงเทคนิคอื่นด้วย เช่น schema enforcement
- [ ] ในทางปฏิบัติ องค์กรที่ใช้ ELT ยังต้องมี governance หรือควบคุมการเข้าถึง raw data อย่างไรบ้าง เพื่อไม่ให้กลายเป็นปัญหาด้าน security/compliance
- [ ] มีสถานการณ์ไหนบ้างที่ ETL แบบดั้งเดิมยังคงเหมาะสมกว่า ELT แม้จะมี cloud computing พร้อมใช้งานแล้ว

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
