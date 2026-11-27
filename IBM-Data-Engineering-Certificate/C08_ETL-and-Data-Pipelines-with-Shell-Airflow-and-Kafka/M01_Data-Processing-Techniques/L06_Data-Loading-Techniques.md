# Data Loading Techniques

`Tags: loading, ETL, batch-loading, stream-loading, push-pull, parallel-loading`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L06 Data Loading Techniques               |
| **Date studied**  | 2026-09-18                                |

---

## Table of Contents

- [Overview](#overview)
- [Full Loading vs Incremental Loading](#full-loading-vs-incremental-loading)
- [Stream Loading vs Batch Loading](#stream-loading-vs-batch-loading)
- [Push vs Pull Methodologies](#push-vs-pull-methodologies)
- [Serial vs Parallel Loading](#serial-vs-parallel-loading)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ลงลึกในขั้นตอน loading ของ ETL/ELT โดยครอบคลุมกลยุทธ์การโหลดข้อมูลหลัก ๆ ได้แก่ full loading กับ incremental loading (ซึ่งแบ่งย่อยเป็น stream loading และ batch loading) วิธีการ push กับ pull ในการย้ายข้อมูล และแนวคิด serial กับ parallel loading ที่ส่งผลต่อความเร็วในการโหลดข้อมูล

---

## Full Loading vs Incremental Loading

มีกลยุทธ์การโหลดข้อมูลหลัก 2 แบบ

- **Full Loading** — ใช้เมื่อเริ่มต้น track transaction ใน data warehouse ใหม่ หรือต้องการโหลด initial history เข้าฐานข้อมูล ณ จุดนี้ยังไม่มีข้อมูลอยู่ก่อนเลย (no existing content)
- **Incremental Loading** — ใช้หลังจาก full loading เสร็จแล้ว เพื่อ insert เฉพาะข้อมูลที่เปลี่ยนแปลงไปตั้งแต่การโหลดครั้งก่อนหน้า ข้อมูลจะถูก **append** เข้าไปในฐานข้อมูล ไม่ใช่การเขียนทับ (overwrite) เหมาะสำหรับการสะสม transaction history

```mermaid
flowchart TD
    F[Full Loading<br/>โหลดครั้งแรก ไม่มีข้อมูลเดิม] --> I[Incremental Loading<br/>append เฉพาะข้อมูลที่เปลี่ยนแปลง]
    I --> S[Stream Loading]
    I --> B[Batch Loading]
```

Incremental loading แบ่งย่อยได้อีกเป็น stream loading และ batch loading ขึ้นอยู่กับปริมาณ (volume) และความเร็ว (velocity) ของข้อมูล

---

## Stream Loading vs Batch Loading

| แง่มุม | Stream Loading | Batch Loading |
| --- | --- | --- |
| ความหมาย | อัปเดตข้อมูลแบบต่อเนื่องใน data warehouse/storage ทันทีที่ข้อมูลใหม่มาถึง | อัปเดตข้อมูลเป็นระยะ (periodic) เช่น daily, hourly, weekly |
| ตัวกระตุ้น (trigger) | เหตุการณ์ (event) เช่น sensor แบบ thermostat/motion, social media feed, IoT device หรือเงื่อนไข เช่น ขนาดข้อมูลถึง threshold ที่กำหนด หรือมี user ร้องขอข้อมูล (เช่นดูวิดีโอ/เพลง/เว็บเพจ) | กำหนดตาราง (scheduled) ล่วงหน้า |
| ตัวอย่างเครื่องมือ | ระบบที่รองรับ real-time event | Windows Task Scheduler, Cron job บน Linux, daily stock update |
| เหมาะกับ | ข้อมูล real-time | ข้อมูลที่โหลดเป็นชุดได้อย่างมีประสิทธิภาพ |

---

## Push vs Pull Methodologies

Push และ pull เป็นแนวคิดที่อิงจากโมเดล client-server หรือ publisher-subscriber

- **Push** — ต้นทาง (source) เป็นฝ่าย push ข้อมูลเข้าสู่ data warehouse หรือ storage เอง ใช้ได้กับ batch loading แต่เหมาะกับ **stream loading** ที่เป็นข้อมูล real-time มากที่สุด
- **Pull** — data warehouse เป็นฝ่าย pull ข้อมูลจากต้นทาง โดย subscribe เพื่อรับข้อมูล เหมาะกับ transaction ที่ scheduled และ **batch loading**

---

## Serial vs Parallel Loading

- **Serial Loading** — ข้อมูลถูก copy แบบเรียงลำดับ ทีละอย่าง เป็นวิธี default ที่ data warehouse ใช้โหลดข้อมูล
- **Parallel Loading** — ใช้เมื่อต้องโหลดข้อมูลจากหลายแหล่งพร้อมกัน หรือแบ่งข้อมูลจากแหล่งเดียวออกเป็น chunk แล้วโหลดพร้อมกัน เร็วและมีประสิทธิภาพกว่า serial loading โดยเฉพาะเมื่อข้อมูลมีขนาดใหญ่หรือต้องเดินทางไกล การแบ่งไฟล์เดียวออกเป็น chunk เล็ก ๆ แล้วโหลดพร้อมกันก็เป็นอีกวิธีที่ช่วยเพิ่ม loading efficiency ได้

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Full Loading | กลยุทธ์โหลดข้อมูลครั้งแรกที่ยังไม่มีข้อมูลเดิมอยู่ เช่นตอนเริ่ม data warehouse ใหม่ |
| Incremental Loading | กลยุทธ์โหลดเฉพาะข้อมูลที่เปลี่ยนแปลงหลัง full loading โดย append เข้าไป ไม่เขียนทับข้อมูลเดิม |
| Stream Loading | การอัปเดตข้อมูลแบบต่อเนื่องทันทีที่ข้อมูลใหม่มาถึง ตรงข้ามกับ batch loading |
| Batch Loading | การอัปเดตข้อมูลเป็นระยะตามตารางเวลาที่กำหนด เช่น daily, hourly, weekly |
| Push Method | วิธี loading ที่ต้นทางเป็นฝ่ายส่งข้อมูลเข้าสู่ปลายทางเอง เหมาะกับ stream loading |
| Pull Method | วิธี loading ที่ปลายทางเป็นฝ่ายดึงข้อมูลจากต้นทางโดย subscribe เหมาะกับ batch loading |
| Serial Loading | การโหลดข้อมูลแบบเรียงลำดับทีละอย่าง เป็นวิธี default |
| Parallel Loading | การโหลดข้อมูลจากหลายแหล่งหรือหลาย chunk พร้อมกัน เร็วกว่า serial loading |
| Threshold (ในบริบท data loading) | ค่าขีดจำกัดที่กำหนดไว้ เช่นปริมาณข้อมูลที่สะสมถึงระดับหนึ่ง ใช้เป็นตัวกระตุ้น (trigger) ของ stream loading |
| Publisher-Subscriber Model | รูปแบบการสื่อสารที่ publisher ส่งข้อมูล และ subscriber รับข้อมูลที่ตนสมัครรับ ใช้เป็นพื้นฐานของแนวคิด push/pull |

---

## ❓ My Questions & Gaps

- [ ] ในทางปฏิบัติ เครื่องมือ ETL/ELT สมัยใหม่ (เช่น Airflow, Kafka ที่กำลังจะเรียนใน module ถัดไป) ใช้ push หรือ pull method เป็นหลัก
- [ ] parallel loading มีความเสี่ยงเรื่อง data consistency หรือ race condition หรือไม่ ถ้าหลาย chunk เขียนเข้าตารางเดียวกันพร้อมกัน
- [ ] ในกรณีที่ incremental loading ตรวจพบว่าข้อมูลเดิมถูกแก้ไข (update) ไม่ใช่แค่ข้อมูลใหม่ (insert) จะจัดการอย่างไร เพราะวิดีโอพูดถึงแต่การ append

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
