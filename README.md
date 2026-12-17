# B2L3 Post-Test Simulation

> ⚠ **`git clone` จะไม่ได้ไฟล์โปรเจกต์**
> repo นี้มีแค่ `README.md` กับ `HANDOVER.md` ส่วนไฟล์โปรเจกต์ทั้งหมด (`Project.zip`) อยู่ใน **[Releases v1](https://github.com/ninjalnwza/B2L3-Post-Test-Simulation/releases/tag/v1)** ให้โหลดจากตรงนั้น (ดูวิธีที่ [ดาวน์โหลดไฟล์โปรเจกต์](#ดาวน์โหลดไฟล์โปรเจกต์))

ออกแบบผัง (layout), คำนวณจำนวนพนักงาน และจำลองด้วย AnyLogic สำหรับห้อง Post-test **B2L3** ของ ADTH (Tray เท่านั้น)
Senior Project "Operations Design and Simulation for Semiconductor Post-Test Facility", IE จุฬาลงกรณ์มหาวิทยาลัย, 2026

## สรุปสั้น

| | |
|---|---|
| งานเข้า | 145.1 lot/วัน (tester 410 เครื่อง: DOT400 205 + NI_GP4 205) |
| พนักงาน | **20 คนต่อกะ** (FVI 10, MH-OUT 4, Pack+Label+Strap 3, OQA 2, Scrapper 1), **52 คน**รวม shared relief |
| Layout ที่แนะนำ | **A4**: single line จากประตูเข้าด้านล่างไปประตูออกด้านบน มีที่วางรอ OQA 5 คัน, คะแนน 0.724 (อันดับ 1 ในทุกชุดน้ำหนัก) |
| ที่ 20 คนต่อกะ | งานเสร็จ 99.9%, เวลารอ 10–33 นาที, อยู่ในห้องประมาณ 4.9 ชม. |
| รองรับการขยาย | 1.5 เท่าเมื่อ MC มารับทุก 2 ชม., 1.9 เท่าเมื่อมารับทุก 1 ชม. (จัดคนเต็มทุกที่นั่ง 40 ที่) |

**อ่านรายละเอียดทั้งหมดที่ [HANDOVER.md](HANDOVER.md)** เนื้อหาครอบคลุม:
- ผลจำลองและวิธีการ
- ไฟล์ไหนคือฉบับล่าสุด และวิธีรันโมเดล
- ข้อจำกัด
- จุดที่ไฟล์ขัดกัน และงานที่ค้าง

## ดาวน์โหลดไฟล์โปรเจกต์

ไฟล์ทั้งหมด (รายงาน, สไลด์, Excel, โมเดล AnyLogic, CAD, วิดีโอ) อยู่ใน `Project.zip` ขนาด 2.26 GB
- GitHub รับไฟล์ได้ไม่เกิน 2 GB ต่อไฟล์ จึงแบ่งเป็น 2 ส่วนไว้ใน [Releases v1](https://github.com/ninjalnwza/B2L3-Post-Test-Simulation/releases/tag/v1)

**1. โหลดทั้ง 2 ส่วนไว้ในโฟลเดอร์เดียวกัน** (เลือกวิธีใดวิธีหนึ่ง)

- ทางเว็บ: เปิดหน้า Releases v1 แล้วกดโหลด `Project.zip.part01` และ `Project.zip.part02`
- ใช้ GitHub CLI:
  ```
  gh release download v1 -R ninjalnwza/B2L3-Post-Test-Simulation
  ```
- ใช้ PowerShell (ไม่ต้องติดตั้งอะไรเพิ่ม):
  ```
  $b="https://github.com/ninjalnwza/B2L3-Post-Test-Simulation/releases/download/v1"
  "Project.zip.part01","Project.zip.part02" | % { Invoke-WebRequest "$b/$_" -OutFile $_ }
  ```

**2. รวมไฟล์** (PowerShell หรือ Command Prompt, รันในโฟลเดอร์ที่มีทั้ง 2 ส่วน):

```
cmd /c copy /b Project.zip.part01+Project.zip.part02 Project.zip
```

**3. แตกไฟล์ `Project.zip`** แบบปกติ (ห้ามแตกไฟล์ part01 หรือ part02 แยกกัน เพราะเป็นไฟล์ที่ถูกตัดครึ่ง แตกเดี่ยว ๆ ไม่ได้)

- เช็คว่ารวมถูกต้องด้วย `Get-FileHash Project.zip` ค่าที่ถูกคือ SHA256 `D4A0E506219A0F84158F1FCC36DA75836C63414BA04DDE91C3CC5D9B19E49312`
- zip นี้เป็น snapshot วันที่ 17 ธ.ค. 2026 ยังไม่มี `HANDOVER.md` และโฟลเดอร์ `scripts\` (สคริปต์ Python ที่ใช้สร้างโมเดล)
