# วิธีออก Ziphers Krack Release

เอกสารนี้ใช้หลังเว็บดาวน์โหลดรองรับการอ่าน GitHub Release อัตโนมัติแล้ว เว็บจะดึง tag ชื่อไฟล์ ขนาด และลิงก์ดาวน์โหลดจาก release ล่าสุด จึงไม่ต้องแก้ version แบบ fixed ในเว็บทุกครั้ง

## 1. กำหนดเวอร์ชัน

ใช้ [Semantic Versioning](https://semver.org/) และให้เลขเดียวกันในไฟล์ต่อไปนี้ของ repository แอป:

- `package.json` และ `package-lock.json`
- `src-tauri/Cargo.toml` และ package `ziphers-krack` ใน `src-tauri/Cargo.lock`
- `src-tauri/tauri.conf.json`

ตัวอย่าง tag: `v2.0.1`

## 2. ตรวจและ build

รันจาก repository `Ziphers Krack`:

```powershell
npm run typecheck
cargo test --manifest-path src-tauri/Cargo.toml
npm run tauri:build
```

ตัวติดตั้ง NSIS จะอยู่ที่:

```text
src-tauri/target/release/bundle/nsis/Zipher Krack_<version>_x64-setup.exe
```

ทดสอบเปิด installer และเปิดแอปบน Windows 10/11 ก่อนเผยแพร่

## 3. เตรียมไฟล์ release

คัดลอก installer ไปไว้ใน `Krack-Release/artifacts/` แล้วตั้งชื่อแบบนี้:

```text
Zipher-Krack_<version>_x64-setup.exe
Zipher-Krack_<version>_x64-setup.exe.sha256
```

สร้าง checksum:

```powershell
Get-FileHash .\artifacts\Zipher-Krack_<version>_x64-setup.exe -Algorithm SHA256
```

โฟลเดอร์ `artifacts/` ถูก ignore เพื่อไม่ให้ binary เข้า Git history

## 4. สร้าง GitHub Release

1. commit และ push เฉพาะเอกสารใน repository `Krack-Release`
2. สร้าง tag รูปแบบ `v<version>` จาก commit ล่าสุด
3. สร้าง GitHub Release จาก tag นั้น
4. แนบ installer `.exe` และไฟล์ `.sha256`
5. เขียน release notes สั้น ๆ ระบุฟีเจอร์หลัก การแก้บั๊ก รองรับ Windows 10/11 x64 และคำเตือนว่าแอปยังไม่ได้ code sign
6. เปิดลิงก์ `https://github.com/ZipherCyprex/Krack-Release/releases/latest` และทดลองดาวน์โหลดไฟล์จริง

GitHub สร้าง Source code ZIP/TAR ให้อัตโนมัติ แต่ archive เหล่านั้นมีเพียงเอกสารจาก repository release นี้ ไม่มี source code ของแอป

## 5. ตรวจหน้าเว็บ

เปิด `/app/ziphers-krack` แล้วตรวจว่า version ชื่อไฟล์ ขนาด และปุ่มดาวน์โหลดตรงกับ GitHub Release ล่าสุด หากเพิ่ง publish อาจต้องรอ cache สูงสุด 1 ชั่วโมงหรือสั่ง rebuild เว็บ
