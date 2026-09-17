# System Objects and Database Configuration

`Tags: RDBMS, system objects, metadata, configuration files, DBA`

| Field            | Value                                         |
| ---------------- | --------------------------------------------- |
| **Certificate**  | IBM Data Engineering Professional Certificate |
| **Course**       | C07 Relational Database Administration (DBA)  |
| **Module**       | M01 Introduction to Database Management       |
| **Lesson**       | L02 Server Objects and Hierarchy              |
| **Date studied** | 2026-09-02                                    |

---

## Table of Contents

- [Overview](#overview)
- [System Objects and Metadata](#system-objects-and-metadata)
- [Metadata Store Names by RDBMS](#metadata-store-names-by-rdbms)
- [Configuration Files](#configuration-files)
- [On-Premises vs Cloud Configuration](#on-premises-vs-cloud-configuration)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบาย system object ซึ่งเก็บ metadata ของฐานข้อมูล และ configuration file ซึ่งเก็บค่าตั้งต้นที่ฐานข้อมูลใช้ตอน start up โดยแต่ละ RDBMS มีชื่อเรียกและตำแหน่งเก็บที่ต่างกัน แต่ทำหน้าที่เดียวกันคือช่วยให้ DBA ตรวจสอบสถานะและปรับแต่ง performance ของฐานข้อมูลได้ นอกจากนี้ยังเปรียบเทียบวิธีปรับ configuration ระหว่างระบบแบบ on-premises กับ cloud-based

---

## System Objects and Metadata

RDBMS เก็บข้อมูลเกี่ยวกับตัวมันเอง เรียกว่า metadata ไว้ใน special database, schema หรือ catalog เช่น ชื่อของ database หรือ table, data type ของ column หรือ access privilege ชื่อเรียกอื่นของแหล่งเก็บข้อมูลนี้ได้แก่ data dictionary และ system catalog ตัว RDBMS เองเป็นผู้ควบคุมและอัปเดต system object เหล่านี้ แต่ผู้ใช้สามารถ query metadata table เพื่อดูข้อมูลเกี่ยวกับ object ต่าง ๆ ในฐานข้อมูลได้ เช่น ตรวจว่า index ใหม่ช่วย performance หรือไม่ จำนวน transaction ณ เวลาใดเวลาหนึ่ง หรือใครกำลัง connect เข้าฐานข้อมูลอยู่

---

## Metadata Store Names by RDBMS

RDBMS แต่ละตัวใช้ชื่อเรียก metadata store ต่างกัน:

| RDBMS | Metadata Store | รายละเอียด |
| ----- | --------------- | ---------- |
| Db2 | Catalog และ Directory | Catalog เก็บตารางข้อมูลเกี่ยวกับทุก object ที่ define ไว้ใน Db2 system เมื่อ user สร้าง แก้ไข หรือลบ object ใด ๆ Db2 จะ insert/update/delete row ใน catalog ที่อธิบาย object นั้นและความสัมพันธ์กับ object อื่น ส่วน Directory เก็บ internal control data ที่ Db2 ใช้ระหว่าง operation ปกติ เช่น database descriptor, access path ของ application และสถานะของ recovery/utility |
| MySQL | System schema | แต่ละ MySQL instance ใหม่มี 4 system database คือ `information_schema`, `mysql`, `performance_schema` และ `sys` ซึ่งแต่ละตัวมี read-only table หลายตาราง |
| PostgreSQL | System catalog | เป็น schema ที่มี table และ view เก็บ metadata ของ object อื่นทั้งหมดในฐานข้อมูล และข้อมูลเพิ่มเติม เช่น เมื่อไหร่ที่มี operation เกิดขึ้น, table/index ถูกเข้าถึงอย่างไร, และฐานข้อมูลอ่านข้อมูลจาก memory หรือต้อง fetch จาก disk |

---

## Configuration Files

ระหว่างการติดตั้งฐานข้อมูล ผู้ใช้ต้องกำหนด parameter เช่น ตำแหน่งของ data directory, port number ที่ service รับ connection, และการจัดสรร memory โดยสามารถใช้ค่า default หรือกำหนดค่าเองตาม environment ก็ได้ ระบบจะบันทึกค่าเหล่านี้ลงไฟล์ที่เรียกว่า configuration file หรือ initialization file และฐานข้อมูลจะใช้ค่าจากไฟล์นี้ตอน start up

Configuration information แบ่งเป็นสองระดับ:

- ค่าทั่วไป เช่น ตำแหน่งของ data/log file และ port ที่ server รับ request
- ค่าเฉพาะทาง เช่น การจัดสรร memory, connection timeout และ maximum packet size ที่ส่งผลต่อ performance

แต่ละ RDBMS ใช้ไฟล์ configuration คนละชื่อ:

| RDBMS | Configuration File |
| ----- | ------------------- |
| Db2 | SQLDBCONF |
| MySQL | `my.ini` (Windows), `my.cnf` (Linux) |
| PostgreSQL | `postgresql.conf` |

---

## On-Premises vs Cloud Configuration

```mermaid
flowchart LR
    subgraph OnPrem[On-Premises]
        A1[Stop database service] --> A2[Edit configuration file] --> A3[Restart service]
    end
    subgraph Cloud[Cloud-Based]
        B1[Select config options at creation] --> B2[Scale via GUI while running]
    end
```

หากต้องการแก้ไข configuration parameter หลังจากฐานข้อมูล start ไปแล้ว วิธีการจะต่างกันตาม environment:

- **On-premises RDBMS**: ต้อง stop database service ก่อน แก้ไขไฟล์ configuration แล้วจึง restart service เพื่อให้ฐานข้อมูลอ่านค่าที่แก้ไขใหม่
- **Cloud-based RDBMS**: เลือก configuration option ตอนสร้าง database ได้เลย และข้อดีอย่างหนึ่งคือสามารถ scale configuration หลายอย่าง เช่น storage size และ compute power ผ่าน graphical interface ได้ในขณะที่ service กำลังทำงานอยู่ โดยไม่ต้องแก้ไฟล์ configuration เอง

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Metadata | ข้อมูลเกี่ยวกับ database เอง เช่น ชื่อ table, data type ของ column, access privilege |
| System Object | object ที่ RDBMS ควบคุมและอัปเดตเองเพื่อเก็บ metadata ของฐานข้อมูล |
| Data Dictionary | ชื่อเรียกอีกอย่างของแหล่งเก็บ metadata ในฐานข้อมูล |
| System Catalog | schema ที่มี table/view เก็บ metadata ของ object ทั้งหมดในฐานข้อมูล (คำที่ PostgreSQL ใช้ และเป็นคำทั่วไปในหลาย RDBMS) |
| Catalog (Db2) | ส่วนหนึ่งของ metadata store ใน Db2 เก็บตารางข้อมูลเกี่ยวกับ object ที่ define ไว้ในระบบ |
| Directory (Db2) | ส่วนหนึ่งของ metadata store ใน Db2 เก็บ internal control data เช่น database descriptor และ access path |
| information_schema | หนึ่งใน system database ของ MySQL ที่เก็บ metadata แบบ read-only |
| Configuration File | ไฟล์ที่เก็บ parameter ตั้งต้นที่ฐานข้อมูลใช้ตอน start up เช่น ตำแหน่ง data directory, port number |
| Initialization File | ชื่อเรียกอีกอย่างของ configuration file |
| Connection Timeout | ค่า configuration ที่กำหนดระยะเวลาก่อนที่ connection ที่ไม่ได้ใช้งานจะถูกตัด |
| Maximum Packet Size | ค่า configuration ที่กำหนดขนาดข้อมูลสูงสุดที่ส่งได้ต่อหนึ่ง packet ระหว่าง client กับ server |

---

## ❓ My Questions & Gaps

- [ ] `information_schema` เป็น standard ที่กำหนดใน SQL standard และมีอยู่ทั้งใน MySQL และ PostgreSQL แต่โครงสร้างหรือ view ที่มีให้ต่างกันมากน้อยแค่ไหน
- [ ] ในระบบ cloud-based RDBMS ที่ไม่ให้ผู้ใช้แก้ configuration file โดยตรง ยังมีบาง parameter ที่ปรับผ่าน GUI ไม่ได้และต้องใช้วิธีอื่น (เช่น parameter group ใน managed service) หรือไม่

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในวิดีโอนี้
