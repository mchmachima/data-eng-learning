# Database Objects

`Tags: RDBMS, database objects, instance, schema, DBA`

| Field            | Value                                         |
| ---------------- | --------------------------------------------- |
| **Certificate**  | IBM Data Engineering Professional Certificate |
| **Course**       | C07 Relational Database Administration (DBA)  |
| **Module**       | M01 Introduction to Database Management       |
| **Lesson**       | L02 Server Objects and Hierarchy              |
| **Date studied** | 2026-09-01                                    |

---

## Table of Contents

- [Overview](#overview)
- [Hierarchy of Database Objects](#hierarchy-of-database-objects)
- [Instance](#instance)
- [Schema](#schema)
- [Common Database Objects](#common-database-objects)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้อธิบาย hierarchy ของ database object ใน RDBMS ตั้งแต่ instance ไปจนถึง schema และ object ต่าง ๆ ที่อยู่ภายใน เช่น table, index และ constraint การเข้าใจ hierarchy นี้ช่วยให้ DBA จัดการเรื่อง security, maintenance และ accessibility ของฐานข้อมูลได้อย่างเป็นระบบ แม้ว่ารายละเอียดจะแตกต่างกันบ้างในแต่ละ RDBMS product

---

## Hierarchy of Database Objects

```mermaid
flowchart TD
    A[Instance] --> B[Database]
    B --> C[Schema]
    C --> D[Tables / Constraints / Indexes / Keys / Views / Aliases / Triggers / Log files]
```

RDBMS ส่วนใหญ่เริ่มจาก instance ซึ่งสามารถมีได้มากกว่าหนึ่ง database และในแต่ละ database จะพบ schema อย่างน้อยหนึ่งระดับ โดย schema บาง RDBMS ถือว่าเป็น parent object ของ database และบาง RDBMS ถือว่าเป็น database object เอง ภายใน schema จึงเป็นที่อยู่ของ database object เช่น table, constraint และ index

---

## Instance

Instance คือ logical boundary สำหรับ database หรือกลุ่มของ database ที่ใช้จัดระเบียบ database object และตั้งค่า configuration parameter แต่ละ database ภายใน instance มีชื่อไม่ซ้ำกัน มี system catalog table เป็นของตัวเองเพื่อติดตาม object ภายใน database และมี configuration file เป็นของตัวเอง

สามารถสร้างได้มากกว่าหนึ่ง instance บน physical server เดียวกัน โดย database และ object ภายในแต่ละ instance จะแยกจากกันโดยสมบูรณ์ (isolated) การใช้หลาย instance มีประโยชน์ในกรณีเช่น:

- แยก environment สำหรับ development และ production
- จำกัดการเข้าถึงข้อมูลที่ sensitive
- ควบคุม administrative access ระดับสูง

ไม่ใช่ทุก RDBMS ที่ใช้แนวคิด instance บางระบบจัดการ configuration ผ่าน database พิเศษแทน ส่วนใน cloud-based RDBMS คำว่า instance หมายถึง running copy ของ service หนึ่งชุด

---

## Schema

Schema คือ database object ชนิดพิเศษที่ใช้จัดกลุ่ม database object อื่น ๆ เชิง logical เช่น table, index และ constraint สามารถอยู่ภายใต้ schema เดียวกันได้ เมื่อสร้าง database object ใหม่ สามารถกำหนดให้ object นั้นอยู่ใน schema ใดก็ได้

Schema ช่วยกำหนดว่า database object ถูกตั้งชื่ออย่างไรและป้องกันการอ้างอิงที่กำกวม (ambiguous reference) ใน RDBMS ส่วนใหญ่ default schema คือ user schema ของผู้ใช้ที่ login อยู่ในขณะนั้น นอกจากนี้ RDBMS หลายตัวยังใช้ schema พิเศษเพื่อเก็บ configuration และ metadata ของ database เช่น system schema ที่เก็บรายชื่อ user, สิทธิ์การเข้าถึง, ข้อมูล index, database partition และ user-defined data type

---

## Common Database Objects

การสร้างและจัดการ database object ทำได้ผ่าน GUI tool, script หรือ API และหากใช้ SQL จะใช้ Data Definition Language (DDL) statement เช่น `CREATE` หรือ `ALTER`

| Object     | คำอธิบาย                                                                                      |
| ---------- | --------------------------------------------------------------------------------------------- |
| Table      | โครงสร้างเชิง logical ที่เก็บข้อมูลในรูปแบบ row และ column                                    |
| Constraint | กฎที่บังคับใช้เพื่อรักษาความถูกต้องของข้อมูล เช่น employee number ต้อง unique                 |
| Index      | ชุดของ pointer ที่ช่วยเพิ่ม performance และรับประกัน uniqueness ของข้อมูล                     |
| Key        | ระบุ row ในตารางแบบไม่ซ้ำกัน และใช้กำหนดความสัมพันธ์ระหว่างตาราง                              |
| View       | มุมมองอีกแบบของข้อมูลจากตารางหนึ่งหรือหลายตาราง ไม่ใช่ตารางจริงและไม่ต้องมี permanent storage |
| Alias      | ชื่อสำรองของ object เช่น table เพื่อให้อ้างอิงได้สั้นและง่ายขึ้น                              |
| Event      | การกระทำแบบ DML หรือ DDL บน database object ที่สามารถ initiate trigger ได้                    |
| Trigger    | ชุด action ที่ทำงานอัตโนมัติเมื่อมีการ insert, update หรือ delete บนตารางที่กำหนด             |
| Log file   | ไฟล์ที่เก็บข้อมูล transaction ของฐานข้อมูล                                                    |

---

## 📖 Key Terms & Glossary

| Term (ศัพท์)                   | คำอธิบาย (ภาษาไทย)                                                                                    |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Instance                       | logical boundary สำหรับ database หรือกลุ่ม database ที่ใช้จัดระเบียบ object และตั้งค่า configuration  |
| Schema                         | database object เชิง logical ที่จัดกลุ่ม object อื่น ๆ และกำหนดบริบทการตั้งชื่อ (naming context)      |
| Database Object                | สิ่งที่มีอยู่ภายใน database เช่น table, constraint, index, key, view, alias, trigger, event, log file |
| Table                          | โครงสร้างข้อมูลแบบ row และ column                                                                     |
| Constraint                     | กฎที่บังคับใช้เพื่อรักษาความถูกต้องของข้อมูลในตาราง                                                   |
| Index                          | ชุด pointer ที่ช่วยเพิ่มความเร็วในการค้นหาและรับประกัน uniqueness                                     |
| Key                            | ตัวระบุ row แบบไม่ซ้ำในตาราง ใช้เชื่อมความสัมพันธ์ระหว่างตาราง                                        |
| View                           | มุมมองของข้อมูลจากตาราง ไม่ใช่ตารางจริง ไม่ต้องมี storage ถาวร                                        |
| Alias                          | ชื่อสำรองที่ใช้อ้างอิง object แทนชื่อจริง                                                             |
| Event                          | การกระทำแบบ DML/DDL บน object ที่สามารถ trigger การทำงานอื่นได้                                       |
| Trigger                        | ชุด action ที่ทำงานอัตโนมัติเมื่อเกิด insert, update หรือ delete บนตาราง                              |
| Log File                       | ไฟล์เก็บข้อมูล transaction ของ database                                                               |
| Data Definition Language (DDL) | กลุ่มคำสั่ง SQL เช่น `CREATE`, `ALTER` ที่ใช้สร้างหรือจัดการ database object                          |
| System Catalog                 | ชุดตารางที่เก็บข้อมูลเกี่ยวกับ object ต่าง ๆ ภายใน database                                           |

---

## ❓ My Questions & Gaps

- [x] เมื่อ RDBMS ถือว่า schema เป็น parent object ของ database (แทนที่จะเป็น object ภายใน database) มีตัวอย่าง product ใดบ้าง และส่งผลต่อการออกแบบ permission อย่างไร
  - **คำตอบ:** ตัวอย่างที่ชัดคือ Oracle Database ซึ่งแต่ละ user จะมี schema เป็นของตัวเองโดยอัตโนมัติ (schema ผูกกับ user 1:1) และ object ทั้งหมดที่ user นั้นสร้างจะถูกเก็บอยู่ใต้ schema นั้นเสมอ — ในแง่นี้ schema แทบจะเทียบเท่ากับ "พื้นที่" ของ user มากกว่าจะเป็นแค่ object ย่อยของ database ตรงข้ามกับ PostgreSQL หรือ MySQL ที่มองว่า schema เป็นเพียง namespace เชิง logical อยู่ภายใน database และ database เดียวสามารถมีหลาย schema ที่ไม่ได้ผูกกับ user คนใดคนหนึ่งได้ ผลต่อการออกแบบ permission คือ: ใน model แบบ Oracle การให้สิทธิ์มักทำที่ระดับ user/schema โดยตรง (grant สิทธิ์ให้ user แล้ว user นั้นเป็นเจ้าของ schema ไปโดยปริยาย) ส่วนใน model แบบ PostgreSQL การให้สิทธิ์ต้องแยกสองชั้น คือสิทธิ์ระดับ schema (เช่น `USAGE`, `CREATE` บน schema) และสิทธิ์ระดับ object ภายใน schema นั้น (เช่น `SELECT` บนตาราง) ทำให้ยืดหยุ่นกว่าในการให้หลาย user ใช้ schema ร่วมกัน แต่ก็ต้องวางแผน permission ละเอียดกว่า
- [x] system schema ที่เก็บ metadata ต่างจาก user schema ในแง่สิทธิ์การเข้าถึงอย่างไร ผู้ใช้ทั่วไปสามารถ query syV0stem schema ได้หรือไม่
  - **คำตอบ:** โดยทั่วไป user ทั่วไปสามารถ "อ่าน" (SELECT) system schema ได้ แต่ไม่สามารถแก้ไขได้โดยตรง เพราะ system schema เก็บ system catalog ซึ่งฐานข้อมูลจัดการเองโดยอัตโนมัติผ่านคำสั่ง DDL/DML ปกติ (เช่น การรัน `CREATE TABLE` จะไปอัปเดต catalog ให้เอง) ตัวอย่างเช่น PostgreSQL มี schema ชื่อ `information_schema` (มาตรฐาน SQL, อ่านง่าย) และ `pg_catalog` (เฉพาะของ PostgreSQL) ซึ่ง user ทั่วไป query ได้ตามสิทธิ์ที่มีบน object นั้น ๆ เช่น query `information_schema.columns` เพื่อดู column ของตารางที่ตนมีสิทธิ์เข้าถึง แต่จะเห็นเฉพาะ object ที่ตนมี permission เท่านั้น (catalog เองก็มี row-level filtering ตามสิทธิ์ user) ส่วนการเขียนหรือแก้ไข catalog โดยตรงมักสงวนไว้ให้เฉพาะ superuser/DBA เพราะเสี่ยงทำให้ metadata ของทั้งฐานข้อมูลเสียหาย

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในวิดีโอนี้
