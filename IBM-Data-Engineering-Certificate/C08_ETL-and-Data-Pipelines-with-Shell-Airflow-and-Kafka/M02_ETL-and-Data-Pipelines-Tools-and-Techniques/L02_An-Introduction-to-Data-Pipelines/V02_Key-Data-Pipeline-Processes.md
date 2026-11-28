# Key Data Pipeline Processes

`Tags: data-pipeline, monitoring, bottleneck, load-balancing, parallelization, I/O-buffer`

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
- [Key Pipeline Processes](#key-pipeline-processes)
- [Pipeline Monitoring Considerations](#pipeline-monitoring-considerations)
- [Load Balancing and Bottlenecks](#load-balancing-and-bottlenecks)
- [Parallelization](#parallelization)
- [I/O Buffers](#io-buffers)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ขยายภาพของ data pipeline ให้ครอบคลุมมากกว่า extract-transform-load โดยสรุปกระบวนการหลักที่ pipeline ใน production ต้องมี พร้อมสิ่งที่ต้อง monitor เพื่อรักษา data integrity และอธิบายวิธีแก้ปัญหา bottleneck ที่ทำให้การไหลของข้อมูลไม่สม่ำเสมอ ด้วย parallelization และ I/O buffer

---

## Key Pipeline Processes

data pipeline โดยทั่วไปมี process ร่วมกันดังนี้

```mermaid
flowchart LR
    X[Extraction] --> I[Ingestion]
    I --> T[Transformation<br/>optional]
    T --> L[Loading]
    S[Scheduling / Triggering] -.-> X
    M[Monitoring] -.-> X
    M -.-> L
    O[Maintenance and Optimization] -.-> M
```

- **Extraction** — ดึงข้อมูลจากแหล่งข้อมูลหนึ่งแหล่งหรือมากกว่า
- **Ingestion** — นำข้อมูลที่ extract แล้วเข้าสู่ pipeline
- **Transformation** — ขั้นตอนแปลงข้อมูลภายใน pipeline (optional)
- **Loading** — โหลดข้อมูลลงปลายทางสุดท้าย
- **Scheduling / Triggering** — กลไกกำหนดเวลาหรือกระตุ้นให้ job รัน
- **Monitoring** — เฝ้าดูการทำงานของ workflow ทั้งหมด
- **Maintenance and Optimization** — ดูแลและปรับปรุงตามที่จำเป็นเพื่อให้ pipeline ทำงานได้ราบรื่น

---

## Pipeline Monitoring Considerations

เมื่อ pipeline ขึ้น production แล้วต้อง monitor เพื่อให้มั่นใจใน data integrity โดยมีประเด็นหลักดังนี้

- **Latency** — เวลาที่ data packet ใช้ไหลผ่าน pipeline
- **Throughput demand** — ปริมาณข้อมูลที่ผ่าน pipeline ตามช่วงเวลา
- **Errors and failures** — เกิดจากปัจจัย เช่น network overload หรือความล้มเหลวที่ระบบต้นทางหรือปลายทาง
- **Utilization rate** — สัดส่วนที่ทรัพยากรของ pipeline ถูกใช้งานเต็มที่ ซึ่งส่งผลต่อต้นทุน
- **Logging and alerting** — pipeline ควรมีระบบบันทึก event และแจ้งเตือน administrator เมื่อเกิดความล้มเหลว

---

## Load Balancing and Bottlenecks

ในอุดมคติ เมื่อ stage หนึ่งประมวลผล packet เสร็จ packet ถัดไปในคิวควรพร้อมส่งให้ทันที stage จึงไม่ต้องว่างรอ และไม่มี bottleneck ต้นทาง เมื่อขยายแนวคิดนี้ไปทุก stage หมายความว่าทุก stage ควรใช้เวลาประมวลผล packet เท่ากัน ซึ่งเรียกว่า pipeline ถูก **load balanced**

ในทางปฏิบัติ เพราะข้อจำกัดด้านเวลาและต้นทุน pipeline แทบไม่เคย load balance สมบูรณ์ จึงมักมี stage ที่เป็น bottleneck เสมอ ทางแก้คือถ้า stage นั้น parallelize ได้ ก็เร่งให้ใกล้เคียงกับอัตราการไหลของ stage อื่น

---

## Parallelization

ถ้า stage หนึ่งมี latency สูงกว่า stage อื่น (ช่วงสีแดงที่ยาวกว่าในภาพ) สามารถแบ่งข้อมูลออกเป็น 2 stage ที่ทำงานพร้อมกัน เพื่อลด latency ของ stage นั้น แม้จะมี overhead ในการจัดการ parallelization และการรวมผลลัพธ์กลับเข้า pipeline แต่ latency โดยรวมก็ลดลง

วิธีง่าย ๆ คือ replicate process บนหลาย CPU core หรือ thread แล้วกระจาย packet ที่เข้ามาสลับไปยังแต่ละ channel ที่ replicate ไว้

| ประเภท pipeline | ลักษณะ |
| --- | --- |
| Static | pipeline แบบ serial ไม่มี parallelism |
| Dynamic (nonlinear) | pipeline ที่มี parallelism ในบาง stage |

---

## I/O Buffers

แม้จะ parallelize แล้ว การ synchronize ระหว่าง stage ยังทำได้ยาก วิธีแก้ทั่วไปคือใส่ **I/O buffer** ซึ่งเป็นพื้นที่พักข้อมูลระหว่าง stage ที่มี delay ต่างกันหรือไม่คงที่ เพื่อทำให้การไหลของข้อมูลราบรื่น

- ใช้ควบคุม output ของ stage ที่มีอัตราการประมวลผลไม่คงที่ จึงช่วยเพิ่ม throughput ได้
- buffer อินพุตและเอาต์พุตเดี่ยวยังใช้กระจายและรวบรวมงานของ stage ที่ parallelize ไว้

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Ingestion | การนำข้อมูลที่ extract แล้วเข้าสู่ pipeline |
| Utilization Rate | สัดส่วนที่ทรัพยากรของ pipeline ถูกใช้งานเต็มที่ ส่งผลต่อต้นทุน |
| Bottleneck | stage ที่ช้ากว่า stage อื่นจนจำกัดอัตราการไหลของข้อมูลทั้ง pipeline |
| Load Balancing (pipeline) | สภาวะที่ทุก stage ใช้เวลาประมวลผล packet เท่ากัน จึงไม่มี bottleneck และไม่มี stage ว่างรอ |
| Parallelization | การแบ่ง stage ที่ช้าเป็นหลาย channel ที่ทำงานพร้อมกัน เพื่อลด latency ของ stage นั้น |
| Static Pipeline | pipeline แบบ serial ที่ไม่มี parallelism |
| Dynamic Pipeline | pipeline แบบ nonlinear ที่มี parallelism ในบาง stage |
| I/O Buffer | พื้นที่พักข้อมูลระหว่าง stage ที่มี delay ต่างกันหรือไม่คงที่ ช่วยทำให้การไหลราบรื่นและเพิ่ม throughput |

---

## ❓ My Questions & Gaps

- [x] overhead ของการ parallelize และรวมผลลัพธ์กลับ มีจุดคุ้มทุนหรือไม่ คือ stage ต้องช้าแค่ไหนจึงคุ้มที่จะ parallelize
  - **คำตอบ:** มีจุดคุ้มทุน โดยหลักคิดคือเวลาที่ประหยัดได้ต้องมากกว่า overhead ที่เพิ่มเข้ามา
    - **เวลาที่ประหยัด:** ถ้า stage ใช้เวลา T และแบ่งเป็น N channel เวลาจะลดเหลือประมาณ T/N
    - **Overhead:** ต้นทุนการกระจาย packet, การสร้าง thread/process และการรวมผลลัพธ์กลับ
    - **เกณฑ์คร่าว ๆ:** ควร parallelize เมื่อ stage นั้นเป็น bottleneck จริง และงานต่อ packet ใหญ่พอเมื่อเทียบกับ overhead ถ้างานเล็กมาก overhead อาจกินเวลาที่ประหยัดได้จนหมด
    - **ข้อควรระวัง:** เพิ่ม channel ได้ผลลดลงเรื่อย ๆ (diminishing returns) และต้องไม่ทำให้ stage อื่นกลายเป็น bottleneck ใหม่ ทางปฏิบัติคือวัดผลจริงก่อนและหลัง
- [x] การกระจาย packet แบบสลับกันไปแต่ละ channel ทำให้ลำดับ packet เปลี่ยนหรือไม่ และ pipeline รักษาลำดับตอนรวมผลลัพธ์อย่างไร
  - **คำตอบ:** ใช่ ลำดับอาจเปลี่ยนได้ เพราะแต่ละ channel ใช้เวลาประมวลผลไม่เท่ากัน packet ที่เข้าทีหลังอาจเสร็จก่อน
    - **ถ้าลำดับไม่สำคัญ:** (เช่น นับหรือรวมค่า) ไม่ต้องทำอะไรเพิ่ม
    - **ถ้าลำดับสำคัญ:** ใส่ sequence number ให้แต่ละ packet แล้วใช้ตัวรวมผลลัพธ์ (merge/collector) จัดเรียงตามเลขก่อนส่งต่อ โดยอาจใช้ I/O buffer พักผลที่เสร็จก่อนเพื่อรอ packet ก่อนหน้า
    - **อีกทางเลือก:** แบ่งข้อมูลตาม key (partition) เพื่อให้ข้อมูลของ key เดียวกันอยู่ใน channel เดียวและคงลำดับภายใน channel นั้น (แนวคิดที่ Kafka ใช้)
- [x] ขนาดของ I/O buffer ควรกำหนดอย่างไร และถ้า buffer เต็มจะเกิดอะไรขึ้นกับ stage ต้นทาง
  - **คำตอบ:** ขนาด buffer เป็นการแลกกันระหว่างความสามารถในการดูดซับความแปรปรวนกับ memory และ latency
    - **การกำหนดขนาด:** ดูจากความแปรปรวนของอัตราการประมวลผลและขนาด burst ของข้อมูล และ memory ที่มี ถ้าเล็กเกินไปจะรองรับ burst ไม่ได้ ถ้าใหญ่เกินไปเปลือง memory และทำให้ packet รอนานขึ้น (latency สูงขึ้น)
    - **เมื่อ buffer เต็ม:** stage ต้นทางจะถูกบล็อกให้รอ (backpressure) จนกว่าจะมีที่ว่าง หรือบางระบบอาจทิ้งข้อมูล (drop) หรือ error ขึ้นกับการออกแบบ
    - **ข้อสังเกต:** buffer ช่วยเรื่องความแปรปรวนระยะสั้นเท่านั้น ถ้า stage ปลายทางช้ากว่าอย่างถาวร buffer ก็จะเต็มอยู่ดี ต้องแก้ที่ bottleneck

---

## 🔗 Resources

- [What is Data Integrity? | IBM](https://www.ibm.com/think/topics/data-integrity) — อธิบายความหมายของ data integrity (ความถูกต้อง ครบถ้วน และสอดคล้องกันของข้อมูลตลอด lifecycle) ประเภท 5 แบบ (entity, physical, referential, domain, user-defined) ความต่างจาก data quality และ data security ภัยคุกคามที่พบบ่อย และ best practice ในการรักษา integrity
