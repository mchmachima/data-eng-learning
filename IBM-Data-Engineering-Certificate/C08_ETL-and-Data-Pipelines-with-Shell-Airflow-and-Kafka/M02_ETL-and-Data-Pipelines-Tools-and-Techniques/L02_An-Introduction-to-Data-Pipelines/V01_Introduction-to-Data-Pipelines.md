# Introduction to Data Pipelines

`Tags: data-pipeline, latency, throughput, data-packet, use-cases`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M02 ETL and Data Pipelines: Tools and Techniques |
| **Lesson**        | L02 An Introduction to Data Pipelines     |
| **Date studied**  | 2026-09-23                                |

---

## Table of Contents

- [Overview](#overview)
- [What Is a Pipeline](#what-is-a-pipeline)
- [Data Pipelines and Data Packets](#data-pipelines-and-data-packets)
- [Latency and Throughput](#latency-and-throughput)
- [Data Pipeline Use Cases](#data-pipeline-use-cases)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบายว่า pipeline คืออะไรและ data pipeline ต่างจาก pipeline ทั่วไปอย่างไร จากนั้นแนะนำตัวชี้วัดประสิทธิภาพสำคัญ 2 ตัวที่ใช้ออกแบบ data pipeline คือ latency และ throughput ปิดท้ายด้วยตัวอย่างการใช้งาน data pipeline ที่หลากหลาย

---

## What Is a Pipeline

pipeline คือชุดของ process ที่ต่อกันเป็นลำดับ โดย output ของ process หนึ่งถูกส่งต่อเป็น input ของ process ถัดไปในสายโซ่ ตัวอย่างในวิดีโอคือการส่งกล่องต่อกันในกลุ่มเพื่อน แต่ละคนเป็น processor ที่ทำหน้าที่เหมือนกัน คือรับกล่องแล้วส่งต่อ ส่วนสายการผลิต (mass production) ก็คล้ายกัน เพียงแต่การแปลง (transformation) ในแต่ละ stage อาจต่างกัน

---

## Data Pipelines and Data Packets

data pipeline คือ pipeline ที่ทำหน้าที่เคลื่อนย้ายหรือแก้ไขข้อมูลโดยเฉพาะ เป้าหมายคือย้ายข้อมูลจากที่หนึ่งหรือรูปแบบหนึ่งไปอีกที่หรืออีกรูปแบบหนึ่ง โดยเป็นระบบที่ extract ข้อมูล ส่งต่อผ่านขั้นตอน transformation (ซึ่งเป็น optional) แล้ว load เป็นขั้นสุดท้าย

บทเรียนนี้โฟกัสที่ data pipeline ในเชิง software ซึ่งขับเคลื่อนด้วย command, program และ processing thread (ไม่ใช่สถาปัตยกรรม hardware ระดับล่าง) โดย bash pipe ใน Linux ใช้เป็นตัวเชื่อม process เหล่านี้เข้าด้วยกันได้

ข้อมูลที่ไหลผ่าน pipeline มองเป็น **data packet** ซึ่งเป็นคำเรียกหน่วยข้อมูลอย่างกว้าง ๆ ขนาดตั้งแต่ record หรือ event เดียวไปจนถึงชุดข้อมูลขนาดใหญ่

```bash
# Chain two processes with a bash pipe: output of the first becomes input of the second
cat access.log | grep "ERROR"
```

---

## Latency and Throughput

ภาพในวิดีโอแสดง packet ที่ต่อคิวรอเข้า pipeline ความยาวของ pipeline แทนเวลาที่ packet หนึ่งชิ้นใช้เดินทางผ่านตลอดสาย (นี่คือ latency) ส่วนช่วงห่างระหว่าง packet ที่เข้ามาติดกันแทนความถี่ที่ข้อมูลถูกป้อนเข้าสาย (นี่คือสิ่งที่กำหนด throughput)

ตัวอย่างด้านล่างสมมติว่ามี 3 stage (Extract, Transform, Load) ใช้ stage ละ 2 วินาที และมี packet ใหม่เข้ามาทุก 2 วินาที

```mermaid
gantt
    dateFormat X
    axisFormat %ss
    section Packet 1
    Extract   :0, 2
    Transform :2, 4
    Load      :4, 6
    section Packet 2
    Extract   :2, 4
    Transform :4, 6
    Load      :6, 8
    section Packet 3
    Extract   :4, 6
    Transform :6, 8
    Load      :8, 10
```

- **Latency:** packet หนึ่งชิ้นใช้ 2 + 2 + 2 = **6 วินาที** ตั้งแต่เข้าจนออก
- **Throughput:** เมื่อ pipeline เต็มแล้ว มี packet เสร็จทุก 2 วินาที หรือ **0.5 packet ต่อวินาที**
- **ข้อสังเกต:** แต่ละ packet ยังใช้เวลา 6 วินาทีเท่าเดิม แต่ packet ต่าง ๆ อยู่คนละ stage พร้อมกัน จึงเสร็จถี่ขึ้น ดังนั้น latency และ throughput เป็นค่าคนละตัวที่ไม่ได้ขึ้นต่อกันโดยตรง

หากเปิดไดอะแกรมไม่ขึ้น ให้อ่านตามข้อความข้างบน: packet 1 ผ่านวินาทีที่ 0-6, packet 2 ผ่านวินาทีที่ 2-8 และ packet 3 ผ่านวินาทีที่ 4-10 ซึ่งซ้อนกันบางส่วน

| แง่มุม | Latency | Throughput |
| --- | --- | --- |
| ความหมาย | เวลารวมที่ packet เดียวใช้ผ่าน pipeline | ปริมาณข้อมูลที่ป้อนผ่าน pipeline ได้ต่อหน่วยเวลา |
| วิธีคิด | ผลรวมของเวลาในแต่ละ processing stage | เพิ่มได้โดยประมวลผล packet ขนาดใหญ่ขึ้นต่อหน่วยเวลา (ภายในขีดจำกัด) |
| ข้อจำกัด | ถูกจำกัดโดย process ที่ช้าที่สุดใน pipeline | ขึ้นกับขนาด packet และอัตราการป้อนเข้า |
| ตัวอย่าง | เวลาโหลดเว็บเพจถูกกำหนดโดยความเร็วของ server ไม่ว่า internet จะเร็วแค่ไหน | ส่งกล่องใบใหญ่ขึ้นในสายเพื่อน เพิ่มผลผลิตได้ (ภายในขีดจำกัด) |

---

## Data Pipeline Use Cases

pipeline ที่ง่ายที่สุดคือแบบที่ไม่มี transformation เลย ตัวอย่างการใช้งานที่กล่าวถึง:

- สำรองไฟล์ (file backup)
- รวมแหล่งข้อมูลดิบที่แยกกันเข้าไปใน data lake
- ย้ายข้อมูล transaction ไปยัง data warehouse
- สตรีมข้อมูลจากอุปกรณ์ IoT เพื่อแสดงผลบน dashboard หรือป้อนระบบ learning
- เตรียมข้อมูลดิบสำหรับพัฒนาหรือใช้งานจริงของ machine learning
- การรับส่งข้อความ เช่น email, SMS หรือการประชุมวิดีโอออนไลน์

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Pipeline (concept) | ชุดของ process ที่ต่อกันเป็นลำดับ โดย output ของ process หนึ่งเป็น input ของ process ถัดไป |
| Data Pipeline | pipeline ที่ทำหน้าที่ย้ายหรือแก้ไขข้อมูลจากที่หนึ่งหรือรูปแบบหนึ่งไปอีกที่หรือรูปแบบหนึ่ง โดย extract, transform (optional) แล้ว load |
| Data Packet | คำเรียกหน่วยข้อมูลที่ไหลผ่าน pipeline อย่างกว้าง ๆ อาจเป็น record หรือ event เดียวไปจนถึงชุดข้อมูลขนาดใหญ่ |
| Latency (data pipeline) | เวลารวมที่ data packet หนึ่งใช้ผ่าน pipeline เท่ากับผลรวมเวลาในแต่ละ stage และถูกจำกัดโดย process ที่ช้าที่สุด |
| Throughput (data pipeline) | ปริมาณข้อมูลที่ป้อนผ่าน pipeline ได้ต่อหน่วยเวลา เพิ่มได้ด้วยการประมวลผล packet ขนาดใหญ่ขึ้น |
| Processor | หน่วยประมวลผลหนึ่งขั้นใน pipeline ที่รับ input แล้วส่ง output ต่อไป |

---

## ❓ My Questions & Gaps

- [x] Latency กับ Throughput ต่างกันอย่างไร และใช้ตอนไหน?
  - **คำตอบ:** สองคำนี้วัดคนละเรื่องกัน
    - **Latency** คือเวลาที่ข้อมูล 1 ชิ้นใช้เดินทางจากต้นทางถึงปลายทาง หน่วยเป็นวินาทีหรือ ms ตอบคำถามว่า "ข้อมูลชิ้นหนึ่งใช้เวลานานแค่ไหน?"
    - **Throughput** คือปริมาณข้อมูลที่ผ่าน pipeline ได้ต่อหน่วยเวลา หน่วยเป็น rows/sec หรือ MB/sec ตอบคำถามว่า "ใน 1 วินาทีส่งผ่านได้กี่ชิ้น?"
    - **เปรียบเทียบกับท่อน้ำ:** Latency คือเทน้ำ 1 แก้วเข้าปลายท่อ แล้วต้องรอกี่วินาทีน้ำถึงจะออกอีกฝั่ง ส่วน Throughput คือท่อปล่อยน้ำออกกี่ลิตรต่อนาที
- [x] "ภายในขีดจำกัด" (within limits) ของการเพิ่มขนาด packet คืออะไร และอะไรเป็นตัวกำหนดจุดที่การเพิ่มขนาดเริ่มไม่ได้ผล
  - **คำตอบ:** การเพิ่มขนาด packet ช่วยให้ throughput สูงขึ้นเพราะลด overhead ต่อ packet (เช่น การเปิดการเชื่อมต่อ, การเรียก process) แต่เพิ่มได้เพียงระดับหนึ่งเท่านั้น จุดที่เริ่มไม่ได้ผลถูกกำหนดโดยคอขวด (bottleneck) ของระบบ ได้แก่
    - **Stage ที่ช้าที่สุด:** pipeline เร็วได้เท่า stage ที่ช้าที่สุดเท่านั้น ถ้า stage นั้นอิ่มตัวแล้ว การเพิ่มขนาด packet ก็ไม่ช่วย
    - **ทรัพยากร:** memory, CPU, disk I/O และ network bandwidth ถ้า packet ใหญ่เกินไปอาจทำให้ memory เต็มหรือ network อิ่มตัว
    - **Latency เพิ่มขึ้น:** packet ใหญ่ขึ้นใช้เวลาประมวลผลต่อชิ้นนานขึ้น และต้องรอสะสมข้อมูลให้ครบก่อน ซึ่งไม่เหมาะกับงานที่ต้องการผลทันที
    - **ความเสี่ยงเมื่อล้มเหลว:** packet ใหญ่ที่ fail ต้องทำซ้ำทั้งก้อน เสียเวลามากกว่า
- [x] ETL pipeline กับ data pipeline ต่างกันอย่างไร หรือ ETL เป็นกรณีหนึ่งของ data pipeline
  - **คำตอบ:** ETL pipeline เป็นกรณีหนึ่งของ data pipeline โดย data pipeline เป็นคำที่กว้างกว่า หมายถึงระบบใด ๆ ที่ย้ายหรือแก้ไขข้อมูลจากที่หนึ่งไปอีกที่หนึ่ง
    - **ETL pipeline:** มีลำดับ Extract → Transform → Load ชัดเจน โดย transform เกิดก่อน load และมักปลายทางเป็น data warehouse
    - **Data pipeline ทั่วไป:** ไม่จำเป็นต้องมี transform (เช่น สำรองไฟล์, ย้ายข้อมูลดิบเข้า data lake) อาจเป็น ELT (load ก่อนแล้วค่อย transform) หรือ streaming แบบ real-time ก็ได้
    - **สรุป:** ETL pipeline ทุกตัวเป็น data pipeline แต่ data pipeline ไม่ได้เป็น ETL ทุกตัว

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
