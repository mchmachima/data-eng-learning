# Storage Engines in MySQL

`Tags: RDBMS, MySQL, storage engine, DBA, InnoDB`

| Field            | Value                                         |
| ---------------- | --------------------------------------------- |
| **Certificate**  | IBM Data Engineering Professional Certificate |
| **Course**       | C07 Relational Database Administration (DBA)  |
| **Module**       | M01 Introduction to Database Management       |
| **Lesson**       | L02 Server Objects and Hierarchy              |
| **Date studied** | 2026-09-03                                    |

---

## Table of Contents

- [Overview](#overview)
- [What is a Storage Engine](#what-is-a-storage-engine)
- [Storage Engines Available in MySQL](#storage-engines-available-in-mysql)
- [Commands for Working with Storage Engines](#commands-for-working-with-storage-engines)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบายว่า MySQL แตกต่างจาก RDBMS อื่นตรงที่รองรับ storage engine ได้หลายแบบ ซึ่งแต่ละแบบมีคุณสมบัติการทำงานต่างกัน เช่น รูปแบบ lock ที่ใช้จัดการ query contention และการรองรับ transaction โดยเนื้อหาครอบคลุมตั้งแต่ storage engine ที่มีให้เลือกใช้ ไปจนถึงคำสั่งที่ DBA ใช้ตรวจสอบและกำหนด storage engine ให้กับ database หรือ table

---

## What is a Storage Engine

Storage engine คือ software component ที่จัดการ operation สำหรับเก็บและบริหารข้อมูลใน database MySQL มีจุดเด่นตรงที่รองรับ storage engine ได้หลายตัวในระบบเดียว ต่างจาก RDBMS ทั่วไปที่มักใช้ storage engine เดียวตายตัว

แต่ละ storage engine มี operational characteristic เฉพาะตัว เช่น ประเภทของ lock ที่ใช้จัดการ query contention และการรองรับ transaction ซึ่งส่งผลต่อ performance ของ database ดังนั้นการเลือก storage engine ควรพิจารณาจากประเภทของข้อมูลที่จะเก็บและ operation ที่จะทำ

แอปพลิเคชันส่วนใหญ่ใช้ storage engine เดียวสำหรับทั้ง database ก็เพียงพอ แต่สามารถกำหนด storage engine แยกเป็นราย table ได้ หากข้อมูลแต่ละ table มีความต้องการต่างกัน

---

## Storage Engines Available in MySQL

| Storage Engine | คำอธิบาย |
| --------------- | --------- |
| **InnoDB** | Storage engine เริ่มต้นของ MySQL ตั้งแต่เวอร์ชัน 5.5 เป็นต้นไป เหมาะกับการเก็บข้อมูลส่วนใหญ่ รองรับ ACID-compliant table และ FOREIGN KEY constraint เพื่อรักษา referential integrity รองรับ commit, rollback และ crash recovery เพื่อป้องกันข้อมูลเสียหาย ใช้ row-level locking และเก็บข้อมูลแบบ clustered index ซึ่งช่วยลด I/O เมื่อ query ผ่าน primary key |
| **MyISAM** | จัดการ non-transactional table เน้นความเร็วในการเก็บและดึงข้อมูล รองรับ full-text search |
| **MEMORY** | เก็บ table แบบ in-memory ทั้งหมด (ชื่อเดิมคือ HEAP) เก็บข้อมูลไว้ใน RAM ทำให้เข้าถึงเร็วกว่าการเก็บบน disk เหมาะกับการ lookup ข้อมูลอ้างอิงที่ต้องการความเร็ว |
| **MERGE** | รวม MyISAM table ที่มีโครงสร้างคล้ายกันหลายตารางให้มองเห็นเป็น table เดียว จัดการ non-transactional table |
| **EXAMPLE** | ใช้สำหรับให้ developer ฝึกสร้าง storage engine ใหม่ และสร้าง table ได้ แต่ไม่เก็บหรือดึงข้อมูลจริง |
| **ARCHIVE** | เก็บข้อมูลปริมาณมาก แต่ไม่รองรับ index |
| **CSV** | เก็บข้อมูลในรูปแบบ Comma Separated Value ในไฟล์ text |
| **BLACKHOLE** | รับข้อมูลเข้ามาเก็บ แต่คืนค่า empty result เสมอ |
| **FEDERATED** | เก็บข้อมูลไว้ที่ remote database |

---

## Commands for Working with Storage Engines

DBA ที่ทำงานกับ storage engine ใน MySQL ควรคุ้นเคยกับคำสั่งต่อไปนี้

**SHOW ENGINES** — แสดง status information ของ storage engine ทั้งหมดที่ server รองรับ ใช้ตรวจสอบว่า storage engine ตัวใดรองรับอยู่ หรือตัวใดเป็น default

```sql
-- แสดงรายการ storage engine ที่ server รองรับและสถานะของแต่ละตัว
SHOW ENGINES;
```

**CREATE TABLE** — สร้าง table โดยระบุ storage engine ผ่าน ENGINE clause หากไม่ระบุ จะใช้ default storage engine (โดยทั่วไปคือ InnoDB)

```sql
-- สร้าง table โดยกำหนด storage engine เป็น InnoDB, CSV และ MEMORY ตามลำดับ
CREATE TABLE Products (i INT) ENGINE = INNODB;
CREATE TABLE Product_Codes (i INT) ENGINE = CSV;
CREATE TABLE History (i INT) ENGINE = MEMORY;
```

**SET** — กำหนด default storage engine ของ session ปัจจุบันผ่านตัวแปร `default_storage_engine` หากต้องการกำหนดให้ทุก session ต้องตั้งค่า `default-storage-engine` ใน configuration file (`my.cnf`)

```sql
-- ตั้งค่า default storage engine ของ session ปัจจุบันเป็น ARCHIVE
SET default_storage_engine=ARCHIVE;
```

**ALTER TABLE** — แปลง table จาก storage engine หนึ่งไปเป็นอีกตัวหนึ่ง

```sql
-- เปลี่ยน storage engine ของ table Products เป็น MEMORY
ALTER TABLE Products ENGINE = MEMORY;
```

โดยรวมแล้ว InnoDB เหมาะกับความต้องการเก็บข้อมูลส่วนใหญ่ แต่การเลือกและตั้งค่า storage engine ที่เหมาะสมกับข้อมูลแต่ละประเภทช่วยให้ได้ประโยชน์ด้าน operation เช่น response time ที่เร็วขึ้นหรือการใช้ storage อย่างมีประสิทธิภาพ

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Storage Engine | software component ที่จัดการ operation สำหรับเก็บและบริหารข้อมูลใน database |
| Query Contention | สถานการณ์ที่หลาย query แย่งเข้าถึงข้อมูลชุดเดียวกันพร้อมกัน จัดการด้วย lock |
| Row-Level Locking | การ lock เฉพาะ row ที่กำลังถูกแก้ไข แทนที่จะ lock ทั้ง table ช่วยให้หลาย transaction ทำงานพร้อมกันได้มากขึ้น |
| Clustered Index | รูปแบบการเก็บข้อมูลที่ row data เรียงลำดับตาม index (มักเป็น primary key) ทำให้ query ผ่าน primary key มี I/O ต่ำ |
| ACID-Compliant | คุณสมบัติของ transaction ที่รับประกัน Atomicity, Consistency, Isolation, Durability |
| Non-Transactional Table | table ที่ไม่รองรับ transaction (ไม่มี commit/rollback) |
| Full-Text Searching | ความสามารถในการค้นหาคำหรือวลีภายใน text column |
| In-Memory Table | table ที่เก็บข้อมูลทั้งหมดไว้ใน RAM แทนที่จะเก็บบน disk |
| default_storage_engine | ตัวแปรที่ใช้กำหนด storage engine เริ่มต้นของ session ปัจจุบันด้วยคำสั่ง SET |

---

## ❓ My Questions & Gaps

- [ ] หากมี table ที่ใช้ storage engine ต่างกันอยู่ใน transaction เดียวกัน (เช่น InnoDB กับ MyISAM) การ commit/rollback จะทำงานอย่างไร เพราะ MyISAM ไม่รองรับ transaction
- [ ] การเปลี่ยน storage engine ด้วย ALTER TABLE บน table ขนาดใหญ่ใน production มีผลกระทบต่อ performance หรือ downtime อย่างไรบ้าง

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในวิดีโอนี้
