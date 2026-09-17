# Database Management Lifecycle

`Tags: DBA, database lifecycle, database design, ERD`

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
- [The Four Stages of the Database Lifecycle](#the-four-stages-of-the-database-lifecycle)
- [Requirements Analysis](#requirements-analysis)
- [Design and Plan](#design-and-plan)
- [Implementation](#implementation)
- [Monitor and Maintain](#monitor-and-maintain)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบาย database lifecycle ซึ่งแบ่งเป็น 4 stage หลัก ได้แก่ requirements analysis, design and plan, implementation และ monitor and maintain โดยแต่ละ stage มี task และ stakeholder ที่เกี่ยวข้องแตกต่างกัน การเข้าใจ lifecycle นี้ช่วยให้ DBA และทีมงานวางแผนตั้งแต่ต้นทางจนถึงการดูแลระบบระยะยาวได้อย่างเป็นระบบ

---

## The Four Stages of the Database Lifecycle

```mermaid
flowchart LR
    A[Requirements Analysis] --> B[Design and Plan]
    B --> C[Implementation]
    C --> D[Monitor and Maintain]
```

Database lifecycle เริ่มจากการวิเคราะห์ requirement ไปจนถึงการดูแลรักษาระบบในระยะยาว โดยแต่ละ stage จะถูกอธิบายในรายละเอียดด้านล่าง

---

## Requirements Analysis

ใน stage นี้ DBA อย่าง Rygel ทำงานร่วมกับ data engineer เพื่อทำความเข้าใจวัตถุประสงค์และขอบเขตของฐานข้อมูลที่จะสร้าง ทีมออกแบบต้องระบุว่าข้อมูลอะไรบ้างที่เกี่ยวข้อง พูดคุยกับ user และ producer ของข้อมูล และพัฒนา sample เช่น report หรือ dashboard เพื่อดูว่า user จะใช้งานข้อมูลอย่างไร stakeholder ที่เกี่ยวข้องอาจรวมถึง developer, data engineer, administrator, end-user, technology manager และ DBA คนอื่น ๆ

Task หลักใน stage นี้ได้แก่:

- วิเคราะห์ความจำเป็นของฐานข้อมูล (analyze the need)
- ระบุเป้าหมายที่ฐานข้อมูลต้องตอบสนอง
- ระบุ user ของฐานข้อมูล

---

## Design and Plan

ใน stage นี้ Rygel พัฒนาแผนสำหรับการ implement ฐานข้อมูล โดยทำงานกับ database object เช่น instance, database, table และ index database model คือตัวแทนของ design ของฐานข้อมูล ว่า instance ไหนมี database และ table อะไร ตารางสัมพันธ์กันอย่างไร และ user เข้าถึงข้อมูลอย่างไร Database architect และ DBA ใช้ Entity Relationship Diagram (ERD) ช่วย model โครงสร้างเหล่านี้

สำหรับ environment แบบ self-managed เช่น on-premise database ต้องพิจารณาเรื่อง size, capacity และ growth ด้วย โดยกำหนด server resource ที่เหมาะสม เช่น storage space, memory, processing power และ log file size รวมถึงวางแผนว่า database object จะถูกจัดเก็บทาง physical อย่างไร เช่น เก็บข้อมูลที่ใช้บ่อยไว้บน high-speed disk array หรือแยก index ออกจาก data เพื่อ performance ที่ดีขึ้น

---

## Implementation

ใน stage นี้ DBA นำ design ที่วางแผนไว้มาสร้างจริง Rygel สร้าง database object เช่น instance, database, table, view และ index รวมถึง configure database security เช่น การให้สิทธิ์เข้าถึง (grant access) กับ user, group และ role ต่าง ๆ เพื่อให้เฉพาะผู้ที่ได้รับอนุญาตเข้าถึง object ได้

งานอื่นในขั้นตอนนี้ได้แก่:

- automate task ที่ทำซ้ำ เช่น backup, restore, deployment เพื่อเพิ่มประสิทธิภาพ
- populate ฐานข้อมูล โดยอาจ import ข้อมูลจากฐานข้อมูลอื่น, export ข้อมูลตาม query จากแหล่งอื่น, หรือ migrate โปรเจกต์จาก environment หนึ่งไปอีก environment เช่นจาก development ไป production

---

## Monitor and Maintain

Stage สุดท้ายคือการดูแล daily operation ของฐานข้อมูล Rygel monitor query ที่รันนานเกินไป (long-running query) และช่วย end-user optimize ให้ทำงานเร็วขึ้นและไม่ใช้ system resource มากเกินไป งานสำคัญอีกอย่างคือการ review report ซึ่ง Relational Database Management System ส่วนใหญ่มี built-in report สำหรับ monitor activity, ระบุ query ที่มีต้นทุนสูง (expensive query), resource wait และรายการอื่น ๆ

งานอื่นใน stage นี้ได้แก่:

- apply upgrade และ security patch ให้ database software
- ติดตามความก้าวหน้าของเทคโนโลยีฐานข้อมูลใหม่ ๆ เพื่อแนะนำและนำมาใช้
- automate deployment และ routine task เช่น backup
- troubleshoot ปัญหาที่เกิดขึ้น และ escalate เมื่อจำเป็น
- ทำ user audit เป็นประจำเพื่อให้แน่ใจว่าเฉพาะ user ที่ได้รับอนุญาตเข้าถึงระบบได้ และเห็นเฉพาะสิ่งที่ควรเห็น
- review log และ alert เพื่อตรวจหา failed login และความพยายามเข้าถึงข้อมูลที่น่าสงสัย
- ดูแล permission ของ user และ application เช่น revoke สิทธิ์ที่ไม่จำเป็นแล้ว และเพิ่ม user/role ใหม่ตามความจำเป็น

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Database Lifecycle | วงจรการจัดการฐานข้อมูล 4 stage: requirements analysis, design and plan, implementation, monitor and maintain |
| Requirements Analysis | stage แรกของ lifecycle ที่วิเคราะห์วัตถุประสงค์และขอบเขตของฐานข้อมูล |
| Stakeholder | ผู้ที่เกี่ยวข้องกับการตัดสินใจในแต่ละ stage เช่น developer, data engineer, end-user |
| Database Model | ตัวแทนของ design ฐานข้อมูล แสดงว่า instance มี database/table อะไร และสัมพันธ์กันอย่างไร |
| Entity Relationship Diagram (ERD) | แผนภาพที่ใช้ model โครงสร้างฐานข้อมูลและความสัมพันธ์ระหว่าง entity |
| Database Architect | ผู้ออกแบบโครงสร้างฐานข้อมูลระดับสูง ทำงานร่วมกับ DBA |
| Logical Design | การออกแบบโครงสร้างข้อมูลในระดับแนวคิด เช่น table และความสัมพันธ์ |
| Physical Design | การวางแผนว่าข้อมูลและ object จะถูกจัดเก็บทางกายภาพอย่างไร เช่น disk array, การแยก index |
| Backup | การสำรองข้อมูลเพื่อป้องกันการสูญหาย |
| Restore | การกู้คืนข้อมูลจาก backup |
| Deployment | การนำระบบหรือการเปลี่ยนแปลงไปใช้งานจริง |
| Long-running Query | query ที่ใช้เวลาประมวลผลนานผิดปกติ ซึ่งอาจกินทรัพยากรระบบมาก |
| Expensive Query | query ที่ใช้ทรัพยากรระบบสูงในการประมวลผล |
| User Audit | การตรวจสอบสิทธิ์และการเข้าถึงของ user เป็นระยะเพื่อความปลอดภัย |
| Permission | สิทธิ์ที่กำหนดให้ user หรือ application เข้าถึงหรือดำเนินการกับ database object ได้ |

---

## ❓ My Questions & Gaps

- [x] Logical design กับ physical design ต่างกันชัดเจนอย่างไรในทางปฏิบัติ และมีเครื่องมือใดช่วย model ทั้งสองแบบ
  - **คำตอบ:** Logical design เน้นที่ "ข้อมูลอะไรบ้าง" และ "สัมพันธ์กันอย่างไร" โดยไม่สนใจว่าจะถูกจัดเก็บบน hardware แบบใด ผลลัพธ์คือ ERD, entity, attribute และความสัมพันธ์ ส่วน physical design เน้นที่ "จะจัดเก็บและเข้าถึงข้อมูลอย่างไรให้เร็วและมีประสิทธิภาพ" เช่น เลือก data type จริง, ออกแบบ index, partitioning, และเลือกประเภท storage เครื่องมือที่ช่วย model ทั้งสองแบบได้แก่ ERD tool ทั่วไปอย่าง Lucidchart, dbdiagram.io หรือ pgAdmin's ERD tool สำหรับ logical design ส่วน physical design มักใช้ฟีเจอร์เฉพาะของแต่ละ DBMS เช่น `EXPLAIN`/execution plan viewer เพื่อดูว่า physical layout ที่ออกแบบไว้มีประสิทธิภาพจริงหรือไม่
- [x] การแยก index ออกจาก data physically ทำได้อย่างไรในระบบ RDBMS ทั่วไป เช่น PostgreSQL หรือ MySQL
  - **คำตอบ:** โดยทั่วไปทำได้ผ่านการกำหนด tablespace แยกกันระหว่างตารางกับ index เช่นใน PostgreSQL ใช้คำสั่ง `CREATE TABLESPACE` เพื่อชี้ tablespace ไปยัง disk หรือ storage device คนละตัว แล้วสร้าง index ด้วย `CREATE INDEX ... TABLESPACE index_space` ส่วน MySQL (InnoDB) รองรับการแยกผ่าน `innodb_file_per_table` ร่วมกับการกำหนด tablespace ของแต่ละ index โดยเฉพาะ วิธีนี้ช่วยกระจาย I/O load ระหว่างการอ่าน table data กับการอ่าน/เขียน index ไปยัง disk คนละตัว ทำให้ query ที่ใช้ index ทำงานได้เร็วขึ้นโดยไม่แย่ง I/O กับการเข้าถึงข้อมูลหลัก

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในวิดีโอนี้
