# ETL Using Shell Scripting

`Tags: ETL, bash, shell-scripting, cron, extract, transform, load`

| Field             | Value                                    |
| ----------------- | ----------------------------------------- |
| **Certificate**   | IBM Data Engineering Professional Certificate |
| **Course**        | C08 ETL and Data Pipelines with Shell, Airflow and Kafka |
| **Module**        | M02 ETL and Data Pipelines: Tools and Techniques |
| **Lesson**        | L01 ETL Using Shell Script                |
| **Date studied**  | 2026-09-23                                |

---

## Table of Contents

- [Overview](#overview)
- [Scenario and Workflow Design](#scenario-and-workflow-design)
- [Setting Up the Script](#setting-up-the-script)
- [Extract: Reading and Buffering the Sensor Data](#extract-reading-and-buffering-the-sensor-data)
- [Transform: Calculating the Stats](#transform-calculating-the-stats)
- [Load: Sending Stats to the Reporting System](#load-sending-stats-to-the-reporting-system)
- [Scheduling with Cron](#scheduling-with-cron)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้สาธิตวิธีสร้าง ETL pipeline อย่างง่ายด้วย bash script ผ่าน use case จริง คือการดึงค่าอุณหภูมิจาก remote sensor ทุกนาที คำนวณค่าสถิติรายชั่วโมง (average, min, max) แล้วส่งผลลัพธ์ไปแสดงบน dashboard พร้อมทั้งอธิบายวิธี schedule ให้ script รันอัตโนมัติด้วย cron

---

## Scenario and Workflow Design

โจทย์คือต้องรายงานค่าเฉลี่ย ค่าต่ำสุด และค่าสูงสุดของอุณหภูมิรายชั่วโมงจาก remote sensor ที่อ่านค่าได้แบบ on-demand แล้วป้อนผลลัพธ์เข้า dashboard ทุกนาที โดยมี API ให้ใช้งาน 2 ตัวคือตัวอ่านอุณหภูมิ (พิมพ์ผลออก standard output) และตัวโหลดค่าสถิติเข้า repository ของ reporting tool

```mermaid
flowchart LR
    S[Sensor] -->|get_temp_api| E[Extract:<br/>append to temperature.log]
    E -->|keep last 60 readings| B[Buffered Log]
    B -->|get_stats.py| T[Transform:<br/>calculate avg/min/max]
    T -->|temp_stats.csv| L[Load:<br/>load_stats_api]
    L --> D[Dashboard]
```

ขั้นตอนหลักของ pipeline คือ extract ค่าจาก sensor และเก็บ log แบบ buffer ล่าสุด 60 รายการ (1 ชั่วโมง) จากนั้น transform ด้วยการเรียก Python script เพื่อคำนวณสถิติ แล้ว load ผลลัพธ์เข้าสู่ระบบ reporting ผ่าน API ที่กำหนดให้

---

## Setting Up the Script

เริ่มต้นด้วยการสร้างไฟล์ shell script ชื่อ `Temperature_ETL.sh` ด้วยคำสั่ง `touch` แล้วเปิดด้วย text editor เช่น gedit จากนั้นใส่ bash shebang เพื่อกำหนดให้ไฟล์นี้เป็น bash shell script และเขียน comment สรุป task ที่ script จะทำ ก่อนเริ่มเติมรายละเอียดจริง

```bash
#!/bin/bash

# Extract a temperature reading from the sensor using get_temp_api
# Append the reading to temperature.log, keeping only the last 60 readings (1 hour)
# Call get_stats.py to calculate temperature stats from the log
# Load the resulting stats into the reporting system using load_stats_api
```

---

## Extract: Reading and Buffering the Sensor Data

ขั้นตอน extract เริ่มจาก initialize ไฟล์ log ด้วยคำสั่ง `touch` แล้วเรียก API เพื่ออ่านค่าอุณหภูมิและ append ผลลัพธ์เข้าไฟล์ log เนื่องจากต้องการเก็บแค่ข้อมูล 1 ชั่วโมงล่าสุด (60 การอ่านค่า หากอ่านทุกนาที) จึงต้อง buffer log ให้เหลือ 60 บรรทัดล่าสุดเสมอ โดย overwrite ไฟล์เดิมด้วยเนื้อหาที่ buffer แล้ว

```bash
touch temperature.log

# Call the sensor API and append the reading to the log
get_temp_api >> temperature.log

# Keep only the last 60 lines (1 hour of readings) by overwriting the log
tail -n 60 temperature.log > temperature_buffer.log
mv temperature_buffer.log temperature.log
```

---

## Transform: Calculating the Stats

การ transform ใช้ Python script ชื่อ `get_stats.py` ซึ่งรับไฟล์ input (`temperature.log`) และไฟล์ output (`temp_stats.csv`) เป็น command-line arguments โดยตัว script จะอ่านค่าอุณหภูมิทั้ง 60 รายการ คำนวณค่าเฉลี่ย ค่าต่ำสุด และค่าสูงสุด แล้วเขียนผลลัพธ์ลงไฟล์ CSV

```bash
# Calculate stats from the log and write them to a CSV file
python3 get_stats.py temperature.log temp_stats.csv
```

---

## Load: Sending Stats to the Reporting System

ขั้นตอนสุดท้ายคือโหลดไฟล์ `temp_stats.csv` เข้าสู่ระบบ reporting โดยเรียก API ที่กำหนดให้ พร้อมระบุไฟล์ CSV เป็น command-line argument จากนั้นต้องตั้ง permission ให้ไฟล์ script รันได้ (executable)

```bash
# Load the stats file into the reporting system
load_stats_api temp_stats.csv
```

```bash
# Make the ETL script executable
chmod +x Temperature_ETL.sh
```

---

## Scheduling with Cron

เพื่อให้ ETL job นี้รันอัตโนมัติทุกนาทีตามที่โจทย์ต้องการ ต้อง schedule ผ่าน crontab โดยเปิด crontab editor เพิ่มบรรทัด schedule ที่ระบุให้รันทุกนาทีของทุกวัน แล้วบันทึกและปิด editor เมื่อบันทึกเสร็จ ETL job จะถูก schedule และรันใน production ทันที

```bash
# Open the crontab editor
crontab -e

# Schedule Temperature_ETL.sh to run every minute of every day
* * * * * /path/to/Temperature_ETL.sh
```

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Shebang | บรรทัดแรกของ script (`#!/bin/bash`) ที่ประกาศว่าให้รันไฟล์นี้ด้วย bash shell |
| Buffering (log) | เทคนิคจำกัดขนาด log ให้เหลือแค่ข้อมูลล่าสุดตามจำนวนที่ต้องการ โดย overwrite ไฟล์เดิมด้วยเนื้อหาที่ตัดแล้ว |
| Command line argument | ค่าที่ส่งเข้าไปให้ script หรือโปรแกรมตอนเรียกใช้งานผ่าน command line เช่นชื่อไฟล์ input/output |
| Cron | ชื่อทั่วไปของเครื่องมือที่รัน scheduled job บน Linux/Unix ซึ่งประกอบด้วย shell command หรือ shell script |
| Crontab | ไฟล์ที่เก็บ job และข้อมูล schedule (ย่อจาก cron table) และยังเป็นชื่อคำสั่งที่เปิด text editor เพื่อแก้ไขไฟล์นั้น |
| Executable permission | สิทธิ์ที่อนุญาตให้รันไฟล์เป็นโปรแกรมได้ ตั้งค่าด้วยคำสั่ง `chmod +x` |

---

## ❓ My Questions & Gaps

- [ ] ถ้า `get_temp_api` หรือ `get_stats.py` ทำงานล้มเหลวระหว่าง cron รัน (เช่น API ไม่ตอบสนอง) script นี้จะจัดการ error อย่างไร เพราะตัวอย่างในวิดีโอไม่ได้พูดถึง error handling
- [ ] การรัน cron ทุก 1 นาทีแต่ script ทำงานไม่เสร็จภายใน 1 นาที (เช่น API ช้า) จะเกิดการรันซ้อนกันของ job หรือไม่ และควรป้องกันอย่างไร
- [ ] เหตุใดจึงเลือกใช้ Python script (`get_stats.py`) สำหรับขั้นตอน transform แทนที่จะคำนวณด้วยคำสั่ง bash ล้วน ๆ

---

## 🔗 Resources

- *(ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมถูกกล่าวถึงในเนื้อหานี้)*
