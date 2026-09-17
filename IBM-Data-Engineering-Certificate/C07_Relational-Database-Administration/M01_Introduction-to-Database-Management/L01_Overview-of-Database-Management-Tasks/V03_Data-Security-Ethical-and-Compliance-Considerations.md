# Data Security, Ethical and Compliance Considerations

`Tags: DBA, data security, ethics, compliance`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C07 Relational Database Administration (DBA) |
| **Module**        | M01 Introduction to Database Management   |
| **Lesson**        | L01 Overview of Database Management Tasks |
| **Date studied**  | 2026-09-01                                |

---

## Table of Contents

- [Overview](#overview)
- [Fundamental Ethics](#fundamental-ethics)
- [Secure System Design](#secure-system-design)
- [Compliance Issues](#compliance-issues)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้ (จริง ๆ เป็นบทความ/reading มากกว่าวิดีโอ) พูดถึงความรับผิดชอบของ DBA ในการดูแลความปลอดภัยของข้อมูล ครอบคลุมหลักจริยธรรมพื้นฐานที่ควรใช้เป็นแนวทาง การออกแบบระบบให้ปลอดภัยตั้งแต่ต้น และประเด็น compliance ที่ต้องปฏิบัติตามทั้งระดับกฎหมายและมาตรฐานอุตสาหกรรม เนื้อหานี้สำคัญเพราะ DBA เป็นผู้ควบคุมระบบโดยตรง จึงต้องรับผิดชอบทั้งด้านเทคนิคและจริยธรรมไปพร้อมกัน

---

## Fundamental Ethics

หลักจริยธรรมพื้นฐานที่ควรใช้กำหนด policy และ workflow ด้าน data security ได้แก่:

| หลักการ | ความหมาย |
| --- | --- |
| Transparency | บอกเจ้าของข้อมูลอย่างชัดเจนว่าจะเก็บข้อมูลอะไร ใช้อย่างไร เก็บอย่างไร ใครเข้าถึงได้ และจะทำลายอย่างไรเมื่อใช้เสร็จ |
| Consent | ขอความยินยอมจากเจ้าของข้อมูลก่อนเก็บข้อมูล โดยระบุชัดว่าจะเก็บและใช้ข้อมูลอย่างไร |
| Integrity | ทำตาม procedure และ policy ที่วางไว้อย่างสม่ำเสมอ และช่วยให้คนอื่นในองค์กรทำตามด้วยเช่นกัน |

องค์กรควรพิจารณาสร้าง code of ethics คือเอกสารที่ระบุมาตรฐานและเจตนารมณ์ด้าน security รวมถึง priority, best practice และผู้รับผิดชอบ เพื่อสร้างความคาดหวังร่วมกันและสร้างความไว้วางใจ

---

## Secure System Design

โครงสร้างของระบบเป็นเครื่องมือสำคัญในการรักษาความปลอดภัยของข้อมูล หากออกแบบระบบให้คำนึงถึง security ตั้งแต่ต้น จะป้องกัน breach ได้ง่ายขึ้น ปัจจัยที่ควรพิจารณามีดังนี้:

- **Protection from malicious access** — firewall และเครื่องมือ cybersecurity อื่น ๆ ต้องป้องกันการ hack และ malware อย่างต่อเนื่อง ต้อง update software บ่อย ๆ และให้ความรู้ user เรื่อง phishing
- **Secure storage** — storage ต้องปลอดภัยทั้งจาก malicious access, hardware failure และภัยธรรมชาติ ต้อง backup ข้อมูลสม่ำเสมอเพื่อลด data loss
- **Accurate access** — ให้เฉพาะผู้ที่จำเป็นเข้าถึงข้อมูลได้ โดยกำหนด privilege ให้แต่ละ user ตามความจำเป็น และต้องสอดคล้องกับ data usage agreement
- **Secure movement** — ข้อมูลมีความเสี่ยงถูกดักจับ (interception) มากเป็นพิเศษระหว่างการย้ายเข้า/ออกจาก storage จึงต้องวางแผน transfer method ที่ปลอดภัย
- **Secure archiving** — เมื่อย้ายข้อมูลจาก active storage ไป archive ต้องดูแลความปลอดภัยเทียบเท่า storage หลัก และต้องตรวจสอบ retention ให้สอดคล้องกับ data agreement พร้อมทำลายข้อมูลที่หมดอายุอย่างปลอดภัย

---

## Compliance Issues

การรักษา compliance กับกฎหมายและมาตรฐานที่เกี่ยวข้องเป็นเรื่องสำคัญมาก หากไม่ปฏิบัติตามอาจนำไปสู่ความไม่ปลอดภัยของข้อมูล ความเสียหายต่อชื่อเสียงองค์กร หรือแม้แต่การถูกดำเนินคดีทางกฎหมาย ตัวอย่าง compliance ที่พบบ่อยมีดังนี้ (ไม่ครบทั้งหมด ต้องตรวจสอบตามบริบทขององค์กรเพิ่มเติม):

| ประเภท | ตัวอย่าง |
| --- | --- |
| National/international regulations | HIPAA (สหรัฐฯ, ข้อมูลสุขภาพ), GDPR (ยุโรป), Information Technology Act, 2000 (อินเดีย) |
| Industry standards | PCI DSS สำหรับองค์กรที่เก็บ/ประมวลผลข้อมูลบัตรเครดิต |
| Organization best practices | มาตรฐานภายในองค์กร เช่น employee confidentiality และการปกป้อง intellectual property |

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Transparency | หลักจริยธรรมที่ต้องบอกเจ้าของข้อมูลอย่างชัดเจนว่าจะเก็บและใช้ข้อมูลอย่างไร |
| Consent | การขอความยินยอมจากเจ้าของข้อมูลก่อนเก็บและใช้ข้อมูล |
| Integrity (Ethics) | การทำตาม procedure และ policy อย่างสม่ำเสมอ |
| Code of Ethics | เอกสารที่ระบุมาตรฐานและเจตนารมณ์ด้าน security ขององค์กร |
| Firewall | เครื่องมือ cybersecurity ที่ป้องกันการเข้าถึงระบบโดยไม่ได้รับอนุญาต |
| Phishing | เทคนิคหลอกลวงให้ user เปิดเผยข้อมูลหรือให้สิทธิ์เข้าถึงโดยไม่ตั้งใจ |
| Secure Storage | การจัดเก็บข้อมูลให้ปลอดภัยจากทั้ง malicious access และความเสียหายทางกายภาพ |
| Privilege | สิทธิ์ที่กำหนดให้ user แต่ละคนเข้าถึงหรือดำเนินการกับข้อมูลได้ตามความจำเป็น |
| Data Usage Agreement | ข้อตกลงที่ระบุขอบเขตการใช้งานข้อมูล เช่น ระยะเวลาที่อนุญาตให้ใช้ |
| Secure Archiving | การย้ายข้อมูลไปเก็บใน archive โดยยังคงความปลอดภัยเทียบเท่า storage หลัก |
| HIPAA | กฎหมายด้านข้อมูลสุขภาพของสหรัฐฯ |
| GDPR | กฎหมายคุ้มครองข้อมูลส่วนบุคคลของสหภาพยุโรป |
| PCI DSS | มาตรฐานความปลอดภัยข้อมูลสำหรับองค์กรที่เกี่ยวข้องกับข้อมูลบัตรชำระเงิน |

---

## ❓ My Questions & Gaps

- [x] นอกจาก HIPAA, GDPR, PCI DSS แล้ว มี compliance framework อื่นที่ DBA ควรรู้จักสำหรับองค์กรในไทยหรือไม่ (เช่น PDPA)
  - **คำตอบ:** มี คือ PDPA (Personal Data Protection Act) พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคลของไทย ซึ่งมีหลักการใกล้เคียง GDPR เช่น ต้องขอ consent ก่อนเก็บ/ใช้ข้อมูลส่วนบุคคล ต้องแจ้งวัตถุประสงค์การใช้ข้อมูลอย่างชัดเจน (สอดคล้องกับหลัก Transparency ที่กล่าวถึงในบทความนี้) และต้องมีมาตรการรักษาความปลอดภัยข้อมูลที่เหมาะสม นอกจากนี้องค์กรที่ทำธุรกิจการเงินในไทยอาจต้องพิจารณามาตรฐานของธนาคารแห่งประเทศไทย (ธปท.) เพิ่มเติมด้วย ขึ้นอยู่กับประเภทธุรกิจ
- [x] ในทางปฏิบัติ DBA มีเครื่องมือหรือขั้นตอนอย่างไรในการตรวจสอบว่าข้อมูล archive ที่หมดสิทธิ์การใช้งานแล้วถูกทำลายอย่างสมบูรณ์
  - **คำตอบ:** ขั้นตอนทั่วไปคือ (1) กำหนด retention policy ที่ระบุวันหมดอายุของข้อมูลแต่ละชุดตาม data usage agreement (2) ใช้ automated job หรือ script (เช่น cron job) ตรวจสอบและ flag ข้อมูลที่หมดอายุเป็นระยะ (3) ทำลายข้อมูลด้วยวิธี secure deletion หรือ data erasure เช่น เขียนทับข้อมูลด้วยซอฟต์แวร์เฉพาะทาง ไม่ใช่แค่ลบไฟล์ปกติ และ (4) เก็บ audit log ของการทำลายข้อมูลไว้เป็นหลักฐานว่าทำครบตามขั้นตอน เพื่อใช้ตรวจสอบ compliance ย้อนหลังได้

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในเนื้อหานี้
