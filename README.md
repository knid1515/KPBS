# Krunid Photo Booth Studio — KPBS V1.0

โปรแกรม Photo Booth ภาษาไทยโดยครูนิดสตูดิโอ • วันที่จัดทำ 29 ธันวาคม 2569

เว็บแอป local-first: เปิดกล้อง/อัปโหลดภาพ จัดวางภาพ 1–12 ช่อง ออกแบบกรอบ เลือกฟิลเตอร์ จัดการกิจกรรม และบันทึกภาพใน IndexedDB ภายใน browser โดยไม่ต้องเชื่อมต่อ Google ก่อน ข้อมูลตัวอย่างประกอบด้วย Demo Event, แม่แบบ 100 แบบ (20 หมวด × 5 รูปแบบจากโค้ด), ฟิลเตอร์ 30 แบบ ธีมสี 20 แบบ และภาพทดสอบที่สร้างขึ้นจาก Canvas (ไม่ใช่ภาพบุคคลจริง)

## เริ่มต้น
- เปิด `demo.html` หรือใช้ localhost (แนะนำ): `python -m http.server 8000` จากโฟลเดอร์นี้ แล้วเข้า `http://localhost:8000/demo.html`.
- เลือก Setup Wizard > ถ่ายภาพ > ภาพตัวอย่าง หรืออนุญาตกล้อง > ถ่ายภาพครบช่อง > บันทึก/ส่งออก
- GitHub Pages: อัปโหลดไฟล์ในโฟลเดอร์ GitHub ลง repository root.
- Google Apps Script: ใช้ไฟล์ใน AppsScript กับ Google Sheets แบบ bound script. อ่าน INSTALL_GUIDE.md.
- Source เต็ม: shell.html, style.css, app.js, qr.js, build.py. สร้างไฟล์ deploy ใหม่โดยรัน `python build.py`.
- Tests: tests/test_core.js, tests/test_backend.js, tests/test_browser.py. อ่าน TEST_RESULTS.md.

## สถาปัตยกรรม
Local frontend: HTML/CSS/JS, Canvas, IndexedDB, BroadcastChannel, MediaRecorder, QR encoder local, GIF encoder, ZIP store/CRC32.
Cloud: bound Google Apps Script, google.script.run (GAS โดยตรง) หรือ postMessage bridge (GitHub HTTPS origin ที่ตั้งค่าไว้), Drive ส่วนตัว, Sheets metadata, token เข้าถึงแบบหมดอายุ/เพิกถอนได้.
ไม่ต้องใช้ CDN หรือ API key ภายนอกใน Local Demo.

## ข้อจำกัดที่ต้องทราบ
- 100 แม่แบบเป็น procedural template ไม่ใช่งานอาร์ตแยก 100 ภาพ. สามารถอัปโหลดกรอบ PNG และสร้างเองได้.
- Beauty เป็น soft focus, ลบฉากเขียวแบบ chroma key ไม่ใช่ AI segmentation. AI / DSLR SDK / silent print ยังไม่มี.
- Boomerang เป็น GIF เล่นกลับจากภาพที่ถ่าย ไม่ใช่วิดีโอย้อนกลับสด. Video เป็นคลิป 5 วินาทีโดย MediaRecorder ไม่บันทึกเสียง.
- ภาษาอังกฤษครอบคลุมเมนู/แดชบอร์ดบางส่วน ป้ายควบคุมหลายรายการยังเป็นไทย. Kiosk ไม่มี PIN unlock; ผู้ดูแล Cloud ใช้ชื่อผู้ใช้และรหัสผ่านยาว.
- QR เป็นลิงก์เฉพาะภาพเมื่อเชื่อมต่อ GAS แล้ว; การแสดงผล Live และ Guestbook เป็น local ตาม origin/โปรไฟล์; ไม่ใช่การกระจายภาพหลายเครื่องแบบ realtime.
- Cloud metadata ใช้การสำรองแบบ upsert; ไม่ใช่ multi-device sync เต็มรูปแบบ. ภาพอัปโหลดเมื่อผู้ใช้เลือกเท่านั้น. Assets ขนาดใหญ่ยังอยู่ใน local backup.
- ขนาดภาพพิมพ์คำนวณจาก pixel dimensions ที่ 300 PPI; ความคมชัดขึ้นกับต้นฉบับ; metadata DPI จาก browser อาจไม่ใช่ 300. ใช้ขนาดจริงใน print dialog และตรวจ preview.
- PDF ผ่าน Print > Save as PDF; ไม่ใช่ PDF generator แบบอัตโนมัติ. การพิมพ์เกิดผ่าน dialog ของระบบ.
- ต้องทดสอบบนอุปกรณ์และ deployment จริงก่อนใช้งานกิจกรรมจริง. ยังไม่ได้เผยแพร่ไปยังบัญชีผู้ใช้.
