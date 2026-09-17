# A Day in the Life of a Database Administrator

`Tags: DBA, database administration, monitoring, support tickets`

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
- [Morning Routine: Monitoring and Scheduled Tasks](#morning-routine-monitoring-and-scheduled-tasks)
- [Handling Support Tickets and User Requests](#handling-support-tickets-and-user-requests)
- [Collaborating on New Database Design](#collaborating-on-new-database-design)
- [Wrapping Up the Day](#wrapping-up-the-day)
- [Key Terms & Glossary](#-key-terms--glossary)
- [My Questions & Gaps](#-my-questions--gaps)
- [Resources](#-resources)

---

## Overview

วิดีโอนี้พาไปดูวันทำงานทั่วไปของ Rygel ซึ่งเป็น database administrator (DBA) ตั้งแต่เช้าจรดเย็น เพื่อให้เห็นภาพรวมว่างานของ DBA ประกอบด้วยอะไรบ้างในชีวิตจริง ไม่ใช่แค่ทฤษฎี เนื้อหาครอบคลุมการ monitor ระบบ, การจัดการ support ticket, การร่วมออกแบบฐานข้อมูลใหม่กับทีม และการตั้งค่า alert เพื่อเตรียมพร้อมรับมือปัญหาที่อาจเกิดขึ้น

---

## Morning Routine: Monitoring and Scheduled Tasks

DBA อย่าง Rygel เริ่มวันด้วยการตรวจสอบว่าฐานข้อมูลที่ตนดูแลทำงานปกติและไม่มี error โดยใช้ dashboard ที่ preconfigure ไว้แล้ว เพื่อดูข้อมูลสำคัญได้อย่างรวดเร็ว หากพบ alert ก็จะจัดการแก้ไขทันที จากนั้นจะตรวจสอบว่า scheduled task ที่รันตอนกลางคืน เช่น backup เสร็จสมบูรณ์หรือไม่ และตรวจสอบตารางเวลาของ backup ที่จะรันในคืนถัดไปด้วย

---

## Handling Support Tickets and User Requests

หลังจากตรวจสอบ dashboard และ backup แล้ว Rygel จะเช็คอีเมลเพื่อดู user request ซึ่งส่วนใหญ่มาในรูปแบบ support ticket จาก self-service portal หรือ helpdesk เขาจะทำการ triage ticket เพื่อวางแผนตอบสนอง เช่น:

- ช่วย user ที่มีปัญหา query ทำงานช้าโดยตรวจสอบ query plan และช่วย optimize query
- พูดคุยกับ developer ที่ขอเพิ่ม field ในฐานข้อมูล และแนะนำให้ส่งคำขอผ่าน self-service portal เพื่อ track และบันทึกการตอบสนองอย่างเป็นทางการ

---

## Collaborating on New Database Design

ช่วงบ่าย Rygel เข้าร่วมประชุมวางแผนฐานข้อมูลใหม่ร่วมกับ developer, data engineer และ data architect เพื่อออกแบบฐานข้อมูลที่รองรับ business intelligence workload ที่ต้องการ read performance สูง งานของเขาในที่ประชุมนี้คือ:

- จัดสรร resource ให้เพียงพอต่อการเติบโตของ user base ในอนาคต
- พัฒนา stress testing scenario เพื่อหา maximum load ที่ฐานข้อมูลรับได้
- ใช้ analytics เพื่อกำหนด server resource ที่เหมาะสม เช่น storage space, RAM, processing power และ log file size

---

## Wrapping Up the Day

ก่อนเลิกงาน Rygel ตั้งค่า alert ให้ส่งแจ้งเตือนไปที่มือถือ เพื่อให้รู้ทันทีหาก alert ถูก trigger ระหว่างวันเขายังคงจัดการ support ticket ที่เข้ามาเพิ่มเติม และก่อนกลับบ้านจะตรวจสอบ dashboard และ schedule ของ overnight task อีกครั้งเพื่อความมั่นใจ สรุปแล้ววันทำงานทั่วไปของ DBA ประกอบด้วยการตรวจสอบสถานะฐานข้อมูลและแก้ปัญหา, การตอบ support ticket, การประชุมกับ developer และ stakeholder อื่น ๆ, และการ monitor database activity อย่างต่อเนื่อง

---

## 📖 Key Terms & Glossary

| Term (ศัพท์) | คำอธิบาย (ภาษาไทย) |
| ------------- | -------------------- |
| Database Administrator (DBA) | ผู้ดูแลรับผิดชอบฐานข้อมูล ทั้งการ monitor, แก้ปัญหา, และดูแลความปลอดภัย |
| Dashboard | หน้าจอสรุปข้อมูลสำคัญของระบบแบบ preconfigure เพื่อให้เห็นสถานะได้อย่างรวดเร็ว |
| Alert | การแจ้งเตือนอัตโนมัติเมื่อระบบพบสิ่งผิดปกติหรือเงื่อนไขที่ตั้งไว้ |
| Scheduled Task | งานที่ตั้งให้รันอัตโนมัติตามเวลาที่กำหนด เช่น backup ตอนกลางคืน |
| Support Ticket | คำขอความช่วยเหลือจาก user ที่ส่งผ่าน self-service portal หรือ helpdesk |
| Self-Service Portal | ระบบที่ user ใช้ส่งคำขอหรือปัญหาด้วยตนเอง เพื่อ track และบันทึกการตอบสนอง |
| Query Plan | แผนการทำงานที่ database engine ใช้ในการประมวลผล query หนึ่ง ๆ |
| Query Optimization | กระบวนการปรับปรุง query ให้ทำงานได้เร็วและมีประสิทธิภาพมากขึ้น |
| Stress Testing | การทดสอบระบบด้วย load สูงเพื่อหาขีดจำกัดสูงสุดที่ฐานข้อมูลรับได้ |
| Database Schema | โครงสร้างของฐานข้อมูล เช่น table และ field ที่ประกอบกันอยู่ |

---

## ❓ My Questions & Gaps

- [x] self-service portal กับ helpdesk ต่างกันอย่างไรในแง่ workflow การจัดการ ticket ของ DBA
  - **คำตอบ:** self-service portal คือระบบที่ user กรอกคำขอด้วยตนเองผ่านฟอร์มที่กำหนดไว้ล่วงหน้า (เช่น ระบุประเภทปัญหา ความเร่งด่วน) ทำให้ ticket ถูก track และมีข้อมูลครบตั้งแต่ต้น เหมาะกับคำขอที่มีรูปแบบชัดเจน เช่น ขอเพิ่ม field ในฐานข้อมูล ส่วน helpdesk มักเป็นช่องทางติดต่อโดยตรง (โทร, แชท, อีเมล) ที่เจ้าหน้าที่เป็นคนสร้าง ticket แทน user เหมาะกับปัญหาเร่งด่วนหรือที่ต้องพูดคุยรายละเอียดก่อน ทั้งสองช่องทางสุดท้ายมักถูกรวมเข้าเป็น ticket ในระบบเดียวกันเพื่อให้ DBA จัดการและ track ได้จากที่เดียว
- [x] การตั้งค่า alert ให้ส่งไปมือถือ มักใช้เครื่องมือหรือ service ประเภทใด (เช่น monitoring platform)
  - **คำตอบ:** โดยทั่วไปใช้ monitoring/observability platform เช่น Datadog, Nagios, Zabbix, Prometheus + Alertmanager หรือฟีเจอร์ monitoring ในตัวของ cloud provider (เช่น AWS CloudWatch, Azure Monitor) ซึ่งรองรับการตั้ง alert rule แล้วส่งแจ้งเตือนผ่านช่องทางต่าง ๆ ไปยังมือถือ เช่น push notification ผ่านแอปของ platform เอง, SMS, หรือส่งต่อผ่านเครื่องมือ incident management อย่าง PagerDuty หรือ Opsgenie ที่เชื่อมกับ on-call schedule ของทีม

---

## 🔗 Resources

- ไม่มีลิงก์หรือเอกสารอ้างอิงเพิ่มเติมในวิดีโอนี้
