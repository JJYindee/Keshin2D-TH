# Keshin2D (ฉบับปรับแต่งภาษาไทย)

โปรเจกต์ 2D Avatar บนเบราว์เซอร์ (WebGL2) ที่ดัดแปลงจาก [rotejin/Keshin2D](https://github.com/rotejin/Keshin2D) ภายใต้สัญญาอนุญาต **MIT License**

## การเปิดใช้งานในเครื่อง

- **Windows**: ดับเบิลคลิก `start.bat` หรือรันในเทอร์มินัล:
  ```powershell
  python tools/serve.py
  ```
- เลือกโมเดลจากแถบด้านบน (มีโมเดลตัวอย่าง `kurage02` และ `chiwa` พร้อมร่างจิบิ)
- หน้าควบคุมระยะไกล (Cues): เปิด `http://127.0.0.1:8770/remote.html` (และเปิดหน้าหลักโดยใส่ `?cue=1` ใน URL)
- ใช้งานกับ **OBS**: กดปุ่ม **คัดลอก URL สำหรับ OBS** ด้านล่างแผงควบคุม แล้วนำไปวางใน Browser Source ของ OBS

## การสร้างตัวละคร 2D ของตัวเอง (จากรูปภาพ 1 รูป)

เครื่องมือใน `partsgen/` สามารถใช้ AI (Codex CLI) วาดแยกชิ้นส่วน ตัดเลเยอร์ และสร้างเป็นโมเดล `models/<ชื่อตัวละคร>/` ได้

### 1. ติดตั้งส่วนเสริมที่ยังขาด (รันครั้งเดียว)
จากการตรวจสอบเครื่องปัจจุบัน มี Python, Node.js, Chrome และ Codex CLI พร้อมแล้ว ขาดอีก 2 รายการ:

```powershell
python -m pip install -r tools/requirements.txt
python -I partsgen/tools/pipeline.py install-upscaler
python -I partsgen/tools/pipeline.py check
```

### 2. เริ่มสร้างตัวละคร
1. เตรียมรูปตัวละครที่ต้องการ (1 รูป, เป็นรูปที่ได้รับอนุญาตให้ใช้งาน)
2. เปิด AI Coding Agent ในโฟลเดอร์นี้ แล้วใช้คำสั่งจาก `partsgen/MASTER_PROMPT.md` โดยแก้ 2 บรรทัด: **พาธของรูปภาพ** และ **ชื่อโมเดล (ภาษาอังกฤษ/ตัวเลข)**
3. โมเดลที่สร้างเสร็จจะถูกเก็บไว้ที่ `models/<ชื่อตัวละคร>/` และเลือกเปิดได้ทันทีจากหน้าเว็บ

## การนำขึ้น GitHub Repository ของตัวเอง

โปรเจกต์นี้ถูกลบ `origin` เดิมออกแล้ว เมื่อสร้าง Repository ใหม่บน GitHub ของคุณเสร็จ สามารถเชื่อมและอัปโหลดได้ด้วยคำสั่ง:

```powershell
git add .
git commit -m "Customize Keshin2D with Thai UI"
git remote add origin https://github.com/<username>/<repo-name>.git
git branch -M main
git push -u origin main
```

> หมายเหตุ: กรุณาคงไฟล์ `LICENSE` และ `THIRD_PARTY_NOTICES.md` ไว้ตามเงื่อนไขของ MIT License และ Apache License 2.0 (สำหรับ MediaPipe ใน `vendor/mediapipe/`)
