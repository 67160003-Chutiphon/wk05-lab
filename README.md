# Week 05 - JavaScript Mini Projects

โปรเจคนี้เป็นแบบฝึกหัดการเขียน JavaScript พื้นฐาน สำหรับ Lab Week 05 โดยมีทั้งหมด 6 โปรเจค แต่ละโปรเจคจะฝึกการใช้ JavaScript ในด้านต่างๆ

---

## รายการโปรเจคทั้งหมด

### 1. Counter (ตัวนับ)

**ไฟล์:** `counter.html`

โปรแกรมนับเลข สามารถกดเพิ่มหรือลดค่าได้

**ฟีเจอร์:**

- ปุ่มเพิ่มค่า (+)
- ปุ่มลดค่า (-)
- แสดงผลตัวเลขปัจจุบัน

**JavaScript ที่ใช้:**

- ตัวแปร `let count` เก็บค่าตัวนับ
- ฟังก์ชัน `increase()` เพิ่มค่า
- ฟังก์ชัน `decrease()` ลดค่า
- ฟังก์ชัน `updateDisplay()` อัปเดตหน้าจอ
- `document.getElementById()` ดึง element จาก DOM

---

### 2. Color Flipper (สุ่มสี)

**ไฟล์:** `color-flipper.html`

โปรแกรมสุ่มเปลี่ยนสีพื้นหลังของหน้าเว็บ

**ฟีเจอร์:**

- กดปุ่มแล้วสุ่มสีใหม่
- แสดงรหัสสีที่สุ่มได้

**JavaScript ที่ใช้:**

- `Math.random()` สุ่มตัวเลข
- การสร้างรหัสสี Hex
- `document.body.style.backgroundColor` เปลี่ยนสีพื้นหลัง

---

### 3. Temperature Converter (แปลงอุณหภูมิ)

**ไฟล์:** `temp-converter.html`

โปรแกรมแปลงหน่วยอุณหภูมิระหว่าง Celsius และ Fahrenheit

**ฟีเจอร์:**

- ใส่ค่า Celsius แปลงเป็น Fahrenheit
- ใส่ค่า Fahrenheit แปลงเป็น Celsius

**JavaScript ที่ใช้:**

- การรับค่าจาก input
- การคำนวณทางคณิตศาสตร์
- สูตร: `F = (C × 9/5) + 32` และ `C = (F - 32) × 5/9`

---

### 4. Dice Roller (ทอยลูกเต๋า)

**ไฟล์:** `dice-roller.html`

โปรแกรมจำลองการทอยลูกเต๋า

**ฟีเจอร์:**

- กดปุ่มทอยลูกเต๋า
- แสดงผลลัพธ์ตัวเลข 1-6

**JavaScript ที่ใช้:**

- `Math.random()` สุ่มตัวเลข
- `Math.floor()` ปัดเศษลง
- การสุ่มเลข 1-6: `Math.floor(Math.random() * 6) + 1`

---

### 5. Number Guessing (เกมทายตัวเลข)

**ไฟล์:** `number-guessing.html`

เกมทายตัวเลขที่คอมพิวเตอร์สุ่มขึ้นมา

**ฟีเจอร์:**

- คอมพิวเตอร์สุ่มตัวเลข
- ผู้เล่นพิมพ์ตัวเลขที่ทาย
- บอกว่าทายถูก/สูงไป/ต่ำไป
- นับจำนวนครั้งที่ทาย

**JavaScript ที่ใช้:**

- `Math.random()` สุ่มคำตอบ
- if-else เปรียบเทียบค่า
- การรับ input จากผู้ใช้

---

### 6. Rock Paper Scissors (เป่ายิ้งฉุบ)

**ไฟล์:** `rock-paper-scissor.html`

เกมเป่ายิ้งฉุบ เล่นกับคอมพิวเตอร์

**ฟีเจอร์:**

- เลือก ค้อน/กระดาษ/กรรไกร
- คอมพิวเตอร์สุ่มเลือก
- ตัดสินผลแพ้/ชนะ/เสมอ
- นับคะแนน

**JavaScript ที่ใช้:**

- การสุ่มตัวเลือกของคอมพิวเตอร์
- if-else หรือ switch ตัดสินผล
- การเปรียบเทียบเงื่อนไข

---

## เทคโนโลยีที่ใช้

| เทคโนโลยี  | การใช้งาน         |
| ---------- | ----------------- |
| HTML5      | โครงสร้างหน้าเว็บ |
| CSS3       | ตกแต่งหน้าตา      |
| JavaScript | ลอจิกและการทำงาน  |

---

## สิ่งที่ได้เรียนรู้

- การใช้ `document.getElementById()` ดึง element
- การใช้ `onclick` event จัดการปุ่มกด
- การใช้ `Math.random()` สุ่มตัวเลข
- การใช้ตัวแปร `let` เก็บค่า
- การเขียนฟังก์ชันใน JavaScript
- การใช้ if-else ตัดสินใจ
- การอัปเดต DOM ด้วย `.textContent`

---

## วิธีใช้งาน

1. Clone หรือ Download โปรเจคนี้
2. เปิดไฟล์ `.html` ที่ต้องการในเบราว์เซอร์
3. ทดลองใช้งานแต่ละโปรแกรม

---

## โครงสร้างโปรเจค

```
wk-05/
├── README.md
├── counter.html
├── color-flipper.html
├── temp-converter.html
├── dice-roller.html
├── number-guessing.html
└── rock-paper-scissor.html
```

---

## ผู้จัดทำ

67160003 Chutiphon

---

## GitHub Repository

https://github.com/67160003-Chutiphon/wk05-lab
