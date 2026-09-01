# Inverter-Solar-power-flow-card-th — Overlap Fix (2026-08-31)

## Repo
https://github.com/jingjoks/Inverter-Solar-power-flow-card-th (Thai fork ของ slipx06/sunsynk-power-flow-card)

## ปัญหา
Home Assistant "PowMr Inverter - Power Monitor" card (compact layout) มีปัญหา เส้นกรอบ/ตัวเลข/ตัวหนังสือ ทับซ้อนกัน

## สาเหตุ + วิธีแก้ (5 ไฟล์)
1. **src/components/compact/bat/bat-elements.ts** — ข้อความแรงดัน/กระแสแบตเตอรี่ (`battery_voltage_183`, `battery_current_191`) ชิดขอบกล่องเกินไป (x=281 ห่างขอบกล่องแค่ 1.5 หน่วย) → เลื่อน x เป็น 291 (2 จุด)
2. **src/components/compact/pv/pv-elements.ts** — ป้ายชื่อ/กระแส PV1-4 (y=94→98) และประสิทธิภาพ/แรงดัน PV1-4 (y=106→109) รวมถึง total_pv_efficiency (y=156→162) จมเข้าไปในกรอบกล่องของตัวเอง — นี่คือปัญหาที่เห็นในภาพต้นฉบับ (กล่อง PV1/PV2)
3. **src/components/compact/inverter/inverter-elements.ts** + **src/style.ts** — ป้าย "พึ่งพาตนเอง"/"อัตราส่วน" (autarky/ratio) ภาษาไทยยาวเกินจนทับกัน → เพิ่มคลาส `.st3-xs` (font-size 7px) ใน style.ts แล้วเปลี่ยน class ของทั้งสอง label
4. **src/localize/languages/th.json** — ย่อคำแปล "การพึ่งพาตนเอง" → "พึ่งพาตนเอง" (common.autarky และ config.autarky)

## การตรวจสอบ
ใช้ Playwright headless render + สคริปต์ตรวจ overlap ด้วย getBBox() บนทุก `<text>`/`<rect>` ใน shadow DOM: overlap จริงจาก 11 จุด (ก่อนแก้) เหลือ 0 จุด (หลังแก้)

## สถานะปัจจุบัน (2026-08-31)
- แก้ไข + build + ทดสอบเรียบร้อยในแซนด์บ็อกซ์ของ Claude (local git commit SHA `12ca491`)
- **Deploy ไปที่ NAS นี้เรียบร้อยแล้ว:**
  - ติดตั้ง git บน NAS ผ่าน Docker (image `alpine/git`) + wrapper script `~/bin/git` (เพราะ DSM ไม่มี native git)
  - ไฟล์ที่แก้ไขทั้ง 5 ไฟล์ เขียนลงไปแล้ว
  - Build ใหม่บน NAS สำเร็จโดยใช้ Node.js v22 (Package Center) — `npm install --legacy-peer-deps` แล้ว `node_modules/.bin/rollup -c --bundleConfigAsCjs`
  - **Commit บน NAS แล้ว:** SHA `107179f` บน branch `main` ("Fix overlapping text/borders in compact card layout")
  - **ยังไม่ push** — รอ GitHub Personal Access Token จากผู้ใช้

## Next step
เมื่อได้ PAT: ตั้งค่า remote credential บน NAS แล้ว `git push origin main` จาก `/volume1/SmartHomes/github/Inverter-Solar-power-flow-card-th`

## Workflow สำหรับงาน GitHub บน NAS ในอนาคต
โฟลเดอร์ `/volume1/SmartHomes/github` (= `J:\github` บนเครื่อง Windows, = `\\192.168.1.4\SmartHomes\github`) เป็นที่เก็บงาน GitHub ทั้งหมด แยกเป็นโฟลเดอร์ตามชื่อ repo — งานนี้เป็นตัวอย่างแรกที่ตั้งค่าไว้ git wrapper ผ่าน Docker (`~/bin/git`) พร้อมใช้งานสำหรับ repo อื่นๆ ในโฟลเดอร์นี้ด้วย (Bill Energy Card, Live meter card, Reminder-Schedule-Card)

หมายเหตุ: ไฟล์นี้เป็นไฟล์บันทึกสรุปงาน ไม่ได้ถูก track โดย git ของ repo นี้ (อยู่นอกเหนือจาก git status)
