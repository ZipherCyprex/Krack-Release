# Ziphers Krack

แอป Windows สำหรับตรวจสอบความแข็งแรงของรหัส WiFi จากไฟล์ handshake บนเครือข่ายของตัวเองหรือเครือข่ายที่ได้รับอนุญาต พร้อมคลังไฟล์ เครื่องมือวิเคราะห์ ผลลัพธ์ และการเชื่อมต่อ NanoProbe ในแอปเดียว

## ดาวน์โหลด

ดาวน์โหลดตัวติดตั้ง Windows รุ่นล่าสุดจาก [GitHub Releases](https://github.com/ZipherCyprex/Krack-Release/releases/latest) แล้วเลือกไฟล์ที่ลงท้ายด้วย `x64-setup.exe`

- รองรับ Windows 10/11 แบบ 64-bit
- แจกเฉพาะตัวติดตั้งที่ build แล้ว ไม่มี source code ของแอปใน repository นี้
- ไม่มี code-signing certificate จึงอาจพบคำเตือน Microsoft Defender SmartScreen ให้ตรวจชื่อไฟล์และ SHA-256 ในหน้า release ก่อนติดตั้ง

## ใช้งานอย่างรับผิดชอบ

ใช้กับเครือข่ายของตัวเองหรือเครือข่ายที่ได้รับอนุญาตให้ทดสอบเท่านั้น ผู้พัฒนาไม่รับผิดชอบต่อการนำไปใช้โดยไม่ได้รับอนุญาต

## สำหรับผู้ดูแล

ขั้นตอน build และออก release ครั้งถัดไปอยู่ใน [RELEASE.md](./RELEASE.md)
