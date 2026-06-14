---
layout: default
title: Privacy Policy — ปั่นป่วน (Panpuan)
---

# Privacy Policy — ปั่นป่วน (Panpuan)

_Last updated: 2026-06-14_

## TL;DR

**ปั่นป่วน เก็บข้อมูลทุกอย่างไว้บนเครื่องคุณเท่านั้น — เราไม่มี server, ไม่มี account online, ไม่ส่งข้อมูลส่วนตัวให้ใคร**

ระยะทาง, GPS route, สัตว์ที่สะสม, level, coin — ทุกอย่างถูกเก็บใน local database (SwiftData) บนเครื่อง iPhone ของคุณ และจะหายไปทันทีเมื่อคุณลบแอป

---

## What data does Panpuan collect?

### On-device only (ไม่ได้ส่งออกที่ไหน)

- **GPS location** — บันทึกเฉพาะตอนปั่น เพื่อคำนวณระยะทางและวาดเส้นทาง ข้อมูลอยู่ใน SwiftData บนเครื่องเท่านั้น
- **Ride history** — ระยะทาง, เวลา, เส้นทาง (เก็บเป็น polyline บนเครื่อง)
- **Profile data** — ชื่อ, avatar emoji, level, coin, สัตว์ที่ฟัก
- **App preferences** — เสียง mute, voice setting, onboarding state (UserDefaults)

### ไม่เก็บอะไรทั้งนั้น
- ❌ ไม่ใช้ Analytics SDK (Firebase, Mixpanel, Amplitude — ไม่มี)
- ❌ ไม่มี crash reporting third-party (Crashlytics, Sentry — ไม่มี)
- ❌ ไม่เก็บ device ID, IDFA, advertising ID
- ❌ ไม่เก็บ contact list, photo library, microphone

## Third-party services

- **Apple In-App Purchase (StoreKit)** — สำหรับการซื้อ "ปลดล็อกเต็ม" (จ่ายครั้งเดียว) เท่านั้น ข้อมูลการชำระเงินจัดการโดย Apple ทั้งหมด เราไม่เห็น credit card / Apple ID ของคุณ
- **Apple Maps** — ใช้สำหรับวาด ride route ทำงาน on-device

## Children's Privacy (COPPA / PDPA)

แอปนี้ออกแบบสำหรับเด็ก 3-8 ขวบ เนื่องจากเราไม่ collect ข้อมูลใด ๆ จากเครื่องผู้ใช้ (เก็บ on-device 100%) แอปจึงไม่ใช่ "child-directed online service" ตามนิยาม COPPA — ไม่มี personal data ของเด็กถูกส่งออกจากเครื่อง

## Your rights

เนื่องจากข้อมูลทุกอย่างอยู่บนเครื่องของคุณ:
- **ลบข้อมูล** — เปิดแอป → Settings → "ลบบัญชี" ลบทุกอย่างใน 1 ครั้ง (หรือลบแอปได้เลย ข้อมูลทั้งหมดถูกลบทันที)
- **Export** — รุ่นนี้ยังไม่มีฟังก์ชัน export ถ้าต้องการ ติดต่อ leonlek@hotmail.com

## In-App Purchase

- **ปลดล็อกเต็ม** — จ่ายครั้งเดียว ปลดล็อกถาวร ไม่มีการต่ออายุอัตโนมัติ (ราคาแสดงในแอปก่อนยืนยันการซื้อ)
- การชำระเงินผ่าน Apple App Store เท่านั้น — เราไม่เห็นและไม่เก็บข้อมูลการชำระเงิน
- รองรับ Family Sharing และกู้คืนการซื้อได้ในแอป (Settings → "กู้คืนการซื้อ")

## Changes

ถ้ามีการเปลี่ยนแปลง policy เราจะอัปเดตหน้านี้และเปลี่ยน "Last updated" ด้านบน การใช้งานแอปต่อหลังการเปลี่ยนแปลงถือเป็นการยอมรับเงื่อนไขใหม่

## Contact

มีคำถาม? อีเมล **leonlek@hotmail.com**
