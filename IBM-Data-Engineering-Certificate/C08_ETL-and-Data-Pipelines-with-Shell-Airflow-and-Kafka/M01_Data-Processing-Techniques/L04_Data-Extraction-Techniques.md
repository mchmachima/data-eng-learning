# Data Extraction Techniques

`Tags: extraction, data-sources, OCR, web-scraping, API, SQL, NoSQL, edge-computing`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M01 Data Processing Techniques            |
| **Lesson**        | L04 Data Extraction Techniques            |
| **Date studied**  | 2026-09-18                                |

---

## Table of Contents

- [Overview](#overview)
- [Examples of Raw Data Sources](#examples-of-raw-data-sources)
- [Data Extraction Techniques](#data-extraction-techniques)
- [Use Cases: Sources and Techniques Together](#use-cases-sources-and-techniques-together)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ลงลึกในขั้นตอน extraction ของ ETL/ELT มากขึ้น โดยรวบรวมตัวอย่าง raw data source ที่หลากหลาย ตั้งแต่เอกสารกระดาษไปจนถึงข้อมูลพันธุกรรม พร้อมแนะนำเทคนิคการ extract ข้อมูลแต่ละประเภทที่เหมาะสม และปิดท้ายด้วยตัวอย่าง use case ที่จับคู่แหล่งข้อมูลเข้ากับเทคนิค extraction ที่ใช้จริง

---

## Examples of Raw Data Sources

Raw data source มีความหลากหลายมาก โดยวิดีโอยกตัวอย่างไว้ดังนี้

- **เอกสารที่เก็บถาวร (archived)** — text และรูปภาพจากเอกสารกระดาษและ PDF
- **หน้าเว็บ (web pages)** — รวมถึง text, table, รูปภาพ, และ link
- **เสียงและวิดีโอแบบ analog** — บันทึกบนสื่อ เช่น magnetic tape หรือ streaming แบบ real-time
- **ข้อมูลสำรวจและสถิติ** — survey data, statistical และ economic data, รวมถึง transactional data จากธุรกิจ, การเงิน, อสังหาริมทรัพย์, และ point-of-sale (POS)
- **ข้อมูลแบบ event-based** — social media stream, ข้อมูลอากาศจากเครือข่ายสถานีตรวจอากาศ, IoT sensor stream
- **ข้อมูลทางการแพทย์** — ประวัติการสั่งยา, การรักษา, ภาพถ่ายทางการแพทย์ รวมถึงข้อมูลพันธุกรรมส่วนบุคคลที่เข้ารหัสอยู่ใน DNA/RNA sample

ข้อมูลอยู่รอบตัวเราในหลายรูปแบบ และข้อมูลจำนวนมากมีความอ่อนไหวสูงและเป็นข้อมูลส่วนบุคคล จึงต้องระวังเรื่อง privacy และประเด็นอื่น ๆ อย่างรอบคอบ

---

## Data Extraction Techniques

เทคนิคการ extract ข้อมูลมีหลากหลาย ขึ้นอยู่กับชนิดของแหล่งข้อมูลและวัตถุประสงค์การใช้งาน

| เทคนิค | ใช้กับ |
| --- | --- |
| OCR (Optical Character Recognition) | แปลความหมายและแปลง text ที่ scan จากเอกสารกระดาษให้เป็นไฟล์ที่คอมพิวเตอร์อ่านได้ |
| ADC (Analog-to-Digital Converter) | แปลงสัญญาณเสียง analog ให้เป็น digital |
| CCD (Charge-Coupled Device) | จับภาพและแปลงเป็น digital image |
| Polling / Census methods | เก็บความคิดเห็น, แบบสอบถาม, และข้อมูลสถิติสำคัญ |
| Cookies / user logs | ติดตามพฤติกรรมของ human หรือ system |
| Web scraping | crawl หน้าเว็บและค้นหา text, รูปภาพ, ตาราง, และ hyperlink |
| APIs | ดึงข้อมูลจาก online data repository และ feed ต่าง ๆ เช่นหน่วยงานสถิติรัฐบาล, ห้องสมุด, เครือข่ายพยากรณ์อากาศ, online shopping, social network |
| SQL | query ข้อมูลจาก relational database |
| NoSQL | query ข้อมูลจาก document, key-value, graph หรือ non-structured repository อื่น ๆ |
| Edge computing | อุปกรณ์เช่นกล้องวิดีโอที่มี built-in processing สามารถ extract feature จาก raw data ได้ในตัว |
| Biomedical devices | เช่น microfluidic array ที่ extract DNA sequence ได้ |

---

## Use Cases: Sources and Techniques Together

ตัวอย่าง use case ระดับสูงที่จับคู่แหล่งข้อมูล raw กับเทคนิค extraction

```mermaid
flowchart LR
    A[APIs] --> A1[รวมข้อมูลจากหลาย structured source<br/>เข้า central repository]
    A --> A2[เก็บ periodic/asynchronous event<br/>ใน history archive]
    B[Edge Computing] --> B1[ลดปริมาณข้อมูลจาก IoT device<br/>ด้วยการ extract feature ที่ต้องการ]
    C[Medical Imaging / Biometric Sensors] --> C1[เก็บข้อมูลเพื่อวัตถุประสงค์ diagnostic]
```

- **APIs** ใช้ดึงข้อมูลจากหลาย structured data source เพื่อรวมเข้า central repository และใช้เก็บ periodic หรือ asynchronous event ไว้ใน history archive
- **Edge computing** ใช้ลดปริมาณข้อมูลซ้ำซ้อนจำนวนมากจาก IoT device แทนที่จะส่งข้อมูลดิบทั้งหมด โดย extract เฉพาะ feature ที่สนใจออกมาที่ต้นทาง — แต่ในหลายกรณีการ extract ที่ต้นทางแบบนี้ทำได้ยาก จึงย้ายข้อมูลไปเก็บตามสภาพเดิม (as is) เพื่อประมวลผล วิเคราะห์ หรือ modeling ต่อภายหลัง
- **Medical imaging device และ biometric sensor** ใช้เก็บข้อมูลเพื่อวัตถุประสงค์การวินิจฉัย (diagnostic)

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| OCR (Optical Character Recognition) | เทคนิคแปลความหมายและแปลง text ที่ scan จากเอกสารกระดาษให้เป็นไฟล์ที่คอมพิวเตอร์อ่านได้ |
| ADC (Analog-to-Digital Converter) | อุปกรณ์/เทคนิคที่แปลงสัญญาณ analog (เช่นเสียง) ให้เป็นข้อมูล digital |
| CCD (Charge-Coupled Device) | อุปกรณ์ที่จับและแปลงภาพให้เป็น digital image |
| Census | วิธีเก็บข้อมูลสถิติสำคัญ (vital statistics) ของประชากรอย่างเป็นทางการ |
| Cookie | ไฟล์ขนาดเล็กที่ใช้ติดตามพฤติกรรมผู้ใช้บนเว็บ |
| User Log | บันทึกพฤติกรรมการใช้งานของ user หรือ system ที่ใช้ในการติดตาม (tracking) |
| POS (Point of Sale) | ธุรกรรมการซื้อขาย ณ จุดขาย เป็นแหล่งข้อมูล transactional data ที่พบบ่อย |
| IoT (Internet of Things) | เครือข่ายอุปกรณ์ sensor ที่เชื่อมต่ออินเทอร์เน็ต สร้างข้อมูล stream ต่อเนื่อง |
| Edge Computing | การประมวลผลข้อมูลที่ตัวอุปกรณ์ (ต้นทาง) โดยตรง ก่อนส่งข้อมูลต่อ ช่วยลดปริมาณข้อมูลที่ต้องส่ง |
| NoSQL | ฐานข้อมูลที่ไม่ใช้โครงสร้างตารางแบบ relational เช่น document, key-value, graph database |
| Genetic Data (DNA/RNA) | ข้อมูลพันธุกรรมส่วนบุคคลที่เข้ารหัสอยู่ใน DNA/RNA sample ถือเป็นข้อมูลอ่อนไหวสูง |
| Microfluidic Array | biomedical device ที่ใช้ extract DNA sequence จาก sample |

---

## ❓ My Questions & Gaps

- [ ] OCR มีข้อจำกัดอะไรบ้างเมื่อเจอเอกสารลายมือหรือคุณภาพภาพสแกนต่ำ
- [ ] การเลือกใช้ SQL vs NoSQL ในการ extract ข้อมูลขึ้นอยู่กับปัจจัยอะไรบ้างนอกจาก structured/unstructured
- [ ] ข้อมูลที่อ่อนไหวสูงอย่างข้อมูลพันธุกรรมหรือ medical record มีข้อกำหนดด้าน privacy/compliance เฉพาะอะไรบ้างตอน extract (เช่น HIPAA ที่เคยเรียนใน C07)

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในวิดีโอนี้)*
