---
title: MotoHelmet AI API
emoji: 🪖
colorFrom: green
colorTo: gray
sdk: docker
app_port: 7860
---

# MotoHelmet AI — Hugging Face Space Backend

API สำหรับตรวจจับหมวกกันน็อคด้วย `best.onnx` (FastAPI + ONNX Runtime CPU) เพื่อเชื่อมต่อกับหน้าเว็บ MotoHelmet AI

## วิธีติดตั้ง (ฟรี ไม่ต้องใช้บัตร)
1. สร้าง Space ใหม่บน Hugging Face เลือก **Space SDK: Docker** (Blank) และ **CPU basic (free)**
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (`Dockerfile`, `app.py`, `requirements.txt`, `README.md`) พร้อมไฟล์โมเดล **`best.onnx`** ของคุณขึ้นไปที่หน้า Files ของ Space
3. รอ Space build เสร็จ (สถานะเป็น **Running**)
4. คัดลอก URL ของ Space (รูปแบบ `https://username-spacename.hf.space`) ไปวางในเมนู **ตั้งค่า -> Hugging Face** บนหน้าเว็บ MotoHelmet AI
