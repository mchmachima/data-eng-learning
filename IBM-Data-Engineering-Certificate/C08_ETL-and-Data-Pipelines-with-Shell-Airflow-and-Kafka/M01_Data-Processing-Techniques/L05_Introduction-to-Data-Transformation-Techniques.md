# Introduction to Data Transformation Techniques

`Tags: transformation, schema-on-write, schema-on-read, information-loss, ETL, ELT`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L05 Introduction to Data Transformation Techniques |
| **Date studied**  | 2026-09-18                                |

---

## Table of Contents

- [Overview](#overview)
- [Data Transformation Techniques](#data-transformation-techniques)
- [Schema-on-Write vs Schema-on-Read](#schema-on-write-vs-schema-on-read)
- [How Information Can Be Lost in Transformation](#how-information-can-be-lost-in-transformation)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้แนะนำขั้นตอน transformation ของ ETL/ELT อย่างละเอียดขึ้น โดยเริ่มจากเทคนิค transformation ประเภทต่าง ๆ ที่ใช้จัด format ข้อมูลให้เหมาะกับ application ต่อด้วยการเปรียบเทียบแนวคิด schema-on-write (แบบ ETL ดั้งเดิม) กับ schema-on-read (แบบ ELT สมัยใหม่) และปิดท้ายด้วยวิธีต่าง ๆ ที่ข้อมูลอาจสูญหายระหว่าง transformation ไม่ว่าจะตั้งใจหรือไม่ก็ตาม

---

## Data Transformation Techniques

Data transformation เป็นเรื่องของการจัด format ข้อมูลให้เหมาะกับ application ที่จะใช้งาน ครอบคลุมการดำเนินการหลายรูปแบบ

| กลุ่มเทคนิค | รายละเอียด |
| --- | --- |
| Data Typing | การ cast ข้อมูลให้เป็น data type ที่เหมาะสม เช่น integer, float, string, object, category |
| Data Structuring | การแปลงจาก format หนึ่งไปอีก format หนึ่ง เช่น JSON, XML, หรือ CSV ไปเป็น database table |
| Anonymizing / Encrypting | การแปลงข้อมูลเพื่อรักษา privacy และ security |
| Cleaning | ลบ record ที่ซ้ำกัน (duplicate) และเติมค่าที่ขาดหาย (missing value) |
| Normalizing | ทำให้หน่วยของข้อมูลเทียบเคียงกันได้ เช่น แปลงสกุลเงินให้เป็นสกุลเดียวกัน |
| Filtering / Sorting / Aggregating / Binning | เข้าถึงข้อมูลที่ต้องการในระดับความละเอียดที่เหมาะสมและเรียงลำดับอย่างมีเหตุผล |
| Joining / Merging | รวมข้อมูลจากแหล่งที่แตกต่างกันเข้าด้วยกัน |

---

## Schema-on-Write vs Schema-on-Read

```mermaid
flowchart LR
    subgraph Schema-on-Write / ETL
    A1[Raw Data] --> T1[Transform ตาม schema ที่กำหนดไว้] --> L1[Load เข้า Relational DB]
    end
    subgraph Schema-on-Read / ELT
    A2[Raw Data] --> L2[Load ตามสภาพเดิม] --> T2[Apply schema ตอน read<br/>ad hoc, หลายมุมมอง]
    end
```

| แง่มุม | Schema-on-Write (ETL) | Schema-on-Read (ELT) |
| --- | --- | --- |
| จังหวะกำหนด schema | ต้องปรับข้อมูลให้ตรงกับ schema ที่กำหนดไว้ล่วงหน้า ก่อน load เข้าปลายทาง เช่น relational database | apply schema ให้ raw data ตอน อ่าน (read) ข้อมูลออกมาใช้งาน |
| ข้อดี | ข้อมูลมีโครงสร้างสม่ำเสมอ (consistent) ทำให้ query ในภายหลังเร็วขึ้นและระบบมีเสถียรภาพ | ยืดหยุ่นสูง ดึงมุมมอง (view) ของข้อมูลต้นทางเดียวกันได้หลายแบบด้วย ad hoc schema ผู้ใช้เข้าถึงข้อมูลได้มากขึ้นเพราะไม่ต้องผ่านขั้นตอน preprocessing ที่เข้มงวด |
| ข้อเสีย | จำกัดความหลากหลาย (versatility) ของข้อมูลที่ใช้งานได้ | ต้องมี compute power เพียงพอตอน read เพื่อ apply schema |

---

## How Information Can Be Lost in Transformation

ไม่ว่าจะตั้งใจหรือไม่ก็ตาม มีหลายวิธีที่ข้อมูลอาจสูญหายระหว่าง transformation

โดยทั่วไป raw data มีขนาดใหญ่กว่าข้อมูลที่ transform แล้วมาก เนื่องจากข้อมูลดิบมักมี noise และความซ้ำซ้อน (redundancy) ปะปนอยู่ เราจึงมองว่า information content เป็นเพียง subset หนึ่งของข้อมูลทั้งหมด ดังนั้นเมื่อลดขนาดข้อมูลลง ก็อาจลด information content ลงไปด้วย

สำหรับ ETL ข้อมูลที่สูญหายไปอาจกู้คืนได้หรือไม่ได้ก็ได้ ในขณะที่ ELT เก็บ information content ดั้งเดิมไว้ครบถ้วนเสมอ เพราะข้อมูลถูกคัดลอกไปตามสภาพเดิม (as is)

ตัวอย่างวิธีที่ข้อมูลสูญหายระหว่าง transformation ได้แก่

- **Lossy data compression** — เช่นแปลงค่า floating point ให้เป็น integer หรือลด bit rate ของเสียง/วิดีโอ
- **Filtering** — ปกติ filtering เป็นการเลือกข้อมูลบางส่วนแบบชั่วคราว แต่เมื่อเป็นการกรองแบบถาวร ข้อมูลอาจถูกทิ้งไปอย่างง่ายดาย
- **Aggregation** — เช่นยอดขายเฉลี่ยรายปี เทียบกับยอดขายเฉลี่ยรายวันหรือรายเดือน ยิ่ง aggregate ระดับสูงยิ่งเสีย detail
- **Edge computing devices** — เช่นอุปกรณ์ surveillance ที่ถูกออกแบบให้ stream เฉพาะสัญญาณ alarm ไม่ใช่ raw data ทั้งหมด อาจทำให้เกิด false negative

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Schema-on-Write | แนวทางแบบ ETL ที่ต้องปรับข้อมูลให้ตรงกับ schema ที่กำหนดไว้ล่วงหน้าก่อน load เข้าปลายทาง เพื่อความสม่ำเสมอและ query เร็วขึ้น แลกกับความยืดหยุ่นที่ลดลง |
| Schema-on-Read | แนวทางแบบ ELT ที่ apply schema ให้ raw data ตอน read ข้อมูลออกมาใช้ ยืดหยุ่นกว่าเพราะดึงมุมมองข้อมูลได้หลายแบบจากแหล่งเดียวกัน |
| Data Typing | การ cast ข้อมูลให้เป็น data type ที่เหมาะสม เช่น integer, float, string |
| Data Structuring | การแปลงข้อมูลจาก format หนึ่งไปอีก format หนึ่ง เช่น JSON/XML/CSV ไปเป็น database table |
| Anonymization | เทคนิค transformation ที่ทำให้ไม่สามารถระบุตัวตนเจ้าของข้อมูลได้ เพื่อรักษา privacy |
| Binning | การจัดกลุ่มข้อมูลเชิงตัวเลขเป็นช่วง (bin/bucket) เพื่อดูข้อมูลในระดับความละเอียดที่เหมาะสม |
| Information Content | ปริมาณสาระของข้อมูลที่มีประโยชน์จริง ต่างจากขนาดข้อมูลทั้งหมดที่อาจมี noise/redundancy ปะปนอยู่ |
| Lossy Data Compression | การบีบอัดข้อมูลที่ทำให้สูญเสียรายละเอียดบางส่วนอย่างถาวร เช่นแปลง floating point เป็น integer |
| False Negative | กรณีที่ระบบตรวจจับพลาดไม่ส่งสัญญาณเตือนทั้งที่ควรจะส่ง เช่นใน edge computing device ที่ stream เฉพาะ alarm signal |

---

## ❓ My Questions & Gaps

- [x] ในทางปฏิบัติ schema-on-read ต้องใช้ compute resource มากกว่า schema-on-write แค่ไหน และคุ้มค่าหรือไม่ในสเกลข้อมูลขนาดกลาง
  - **คำตอบ:** schema-on-read ใช้ compute เพิ่มขึ้นตอน **read** เพราะต้อง parse และ apply schema ให้ raw data ทุกครั้งที่ query (แทนที่จะทำครั้งเดียวตอน load แบบ schema-on-write) ทำให้แต่ละ query ช้ากว่าถ้าทำซ้ำ ๆ บนชุดข้อมูลเดิม แต่ในทางกลับกันไม่ต้องเสีย compute/เวลาไปกับขั้นตอน preprocessing ก่อน load เลย สำหรับข้อมูลขนาดกลางที่ query pattern ค่อนข้างคงที่และรู้ schema ล่วงหน้าอยู่แล้ว schema-on-write มักคุ้มค่ากว่าเพราะ query ซ้ำ ๆ ได้เร็ว แต่ถ้าข้อมูลขนาดกลางนั้นต้องถูกสำรวจ (explore) ในมุมมองที่หลากหลายและเปลี่ยนบ่อย หรือทีมยังไม่แน่ใจ schema ที่ต้องการ schema-on-read จะคุ้มกว่าเพราะไม่ต้องออกแบบ/แก้ pipeline ใหม่ทุกครั้งที่ความต้องการเปลี่ยน โดยรวมคือ trade-off ระหว่าง "จ่าย compute ล่วงหน้าครั้งเดียว" (schema-on-write) กับ "จ่าย compute ซ้ำทุกครั้งที่ใช้ แลกกับความยืดหยุ่น" (schema-on-read)
- [x] มีเทคนิคหรือเครื่องมือใดบ้างที่ช่วยตรวจสอบว่า transformation แบบใดทำให้เกิด information loss มากเกินความจำเป็น
  - **คำตอบ:** แนวทางหลักคือเปรียบเทียบสถิติสรุป (summary statistics) ของข้อมูลก่อนและหลัง transform เช่น distribution, mean/variance, จำนวน unique value, และ null rate — ถ้าค่าพวกนี้เปลี่ยนไปมากผิดคาด อาจบ่งชี้ว่าสูญเสีย information เกินจำเป็น เครื่องมือ **data profiling** (เช่น pandas-profiling/ydata-profiling, Great Expectations) ช่วยสร้างรายงานเปรียบเทียบแบบนี้ได้อัตโนมัติ นอกจากนี้ยังมีการตรวจสอบเฉพาะเจาะจงตามประเภท transformation เช่น เช็ค precision loss หลัง lossy compression (เทียบค่าก่อน-หลังแปลงโดยตรง), เช็คว่า aggregation ระดับที่เลือกยังตอบโจทย์ use case หรือไม่ (เช่นเทียบ yearly vs monthly aggregate กับความต้องการจริงของผู้ใช้ปลายทาง), และทำ **data lineage** เพื่อย้อนดูได้ว่าค่าที่ผิดปกติเกิดจากขั้นตอนไหนใน pipeline โดยรวมแล้วไม่มีเครื่องมืออัตโนมัติที่บอกได้ตรง ๆ ว่า "loss มากเกินไป" เพราะขึ้นอยู่กับ use case — ต้องอาศัยการตั้ง threshold หรือ expectation ที่เหมาะกับงานนั้น ๆ ประกอบกับ data profiling tool
- [x] Anonymization กับ Encryption ต่างกันอย่างไรในแง่การนำข้อมูลกลับมาใช้งานได้ (reversibility)
  - **คำตอบ:** **Anonymization** เป็นกระบวนการที่ตั้งใจให้ **ย้อนกลับไม่ได้ (irreversible)** — ลบหรือแปลงข้อมูลที่ระบุตัวตนได้ (เช่น ชื่อ, เลขบัตรประชาชน) ออกไปอย่างถาวร จนไม่สามารถเชื่อมโยงกลับไปหาเจ้าของข้อมูลเดิมได้อีก แม้จะมี key หรือสิทธิ์เข้าถึงเท่าไรก็ตาม ส่วน **Encryption** เป็นการเข้ารหัสข้อมูลด้วย algorithm และ key ซึ่ง **ย้อนกลับได้ (reversible)** โดยเจตนา — ผู้ที่มี decryption key ที่ถูกต้องสามารถถอดรหัสกลับไปเป็นข้อมูลต้นฉบับได้เสมอ พูดง่าย ๆ คือ anonymization เหมาะกับกรณีที่ไม่ต้องการเห็นข้อมูลต้นฉบับอีกเลย (เช่นข้อมูลที่จะแชร์เพื่อการวิจัยสาธารณะ) ในขณะที่ encryption เหมาะกับกรณีที่ต้องการปกป้องข้อมูลระหว่างทางแต่ยังต้องใช้ข้อมูลต้นฉบับได้ในภายหลังโดยผู้ที่ได้รับอนุญาต

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
