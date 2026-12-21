# การตรวจสอบ SUBFORALL PUBLIC 3.0.5

ใช้กับ [SUBFORALL_SETUP_3.0.5.exe ใน Release v3.0.5](https://github.com/Wilson2106/subforall-updates/releases/tag/v3.0.5) ขนาด 100,982,215 ไบต์ สำหรับ Windows x64

## ตรวจไฟล์ก่อนเปิด

เปิด PowerShell ในโฟลเดอร์ดาวน์โหลด แล้วคัดลอกคำสั่งนี้ไปใช้ได้เลย คำสั่งอ่านไฟล์โดยไม่เปิดตัวติดตั้ง

```powershell
$file = '.\SUBFORALL_SETUP_3.0.5.exe'
$expected = 'f7f0135ef956a54edecf3ebbf3c7050d3d1f333a2d42bf79a7d75a08c30b6dcf'
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
if ($actual -ne $expected) { throw 'SHA-256 mismatch. Do not run this file.' }
Write-Output 'SHA-256 matches release 3.0.5'
Get-AuthenticodeSignature -LiteralPath $file | Select-Object Status, SignerCertificate
```

- หากค่าไม่ตรง ให้หยุดและตรวจว่าดาวน์โหลดไฟล์ถูกเวอร์ชัน หากยังไม่ตรง โปรดแจ้งผู้พัฒนา
- รุ่นนี้ยังไม่มีลายเซ็น Authenticode จึงคาดว่าจะเห็น NotSigned ใน Windows ค่าแฮชที่ตรงกันช่วยยืนยันว่าไฟล์ตรงกับรุ่นที่เผยแพร่ แต่ไม่รับรองว่าไฟล์ปลอดภัย
- สแกนไฟล์ด้วยโปรแกรมป้องกันไวรัสที่อัปเดตแล้วก่อนเปิด หากพบคำเตือน ให้หยุดและเก็บชื่อการตรวจพบไว้ อย่าปิดระบบป้องกันหรือเพิ่มข้อยกเว้นเพื่อให้ติดตั้งได้

## ขอบเขตการตรวจ

| รายการ | ผลสำหรับรุ่นนี้ |
| --- | --- |
| SHA-256 ของ EXE | ตรงกับค่า digest ของไฟล์ใน GitHub Release |
| แพ็กเกจภายใน EXE | SHA-256 ตรงกับค่าที่สคริปต์ติดตั้งกำหนด และตรวจ CRC ของ ZIP ผ่าน |
| ช่องอัปเดต | ตรวจลายเซ็น manifest ที่ระบุ PC 3.0.5 ด้วยกุญแจสาธารณะในตัวติดตั้งผ่าน ลายเซ็นนี้ครอบคลุมข้อมูลอัปเดต แยกจากการรับรองผู้เผยแพร่ EXE |
| ผลตรวจมัลแวร์ | ยังไม่มีผลสแกนที่ยืนยันได้ในหน้านี้ [ค้นหารายงาน VirusTotal ด้วย SHA-256](https://www.virustotal.com/gui/file/f7f0135ef956a54edecf3ebbf3c7050d3d1f333a2d42bf79a7d75a08c30b6dcf) ลิงก์นี้อาจยังไม่มีรายงาน |
| สิ่งที่ดาวน์โหลดเพิ่ม | ตัวติดตั้งใช้ PowerShell เตรียม Python ส่วนตัวและติดตั้งแพ็กเกจด้วย pip ผ่านอินเทอร์เน็ต แฮช EXE ไม่ครอบคลุมไฟล์ที่ดาวน์โหลดภายหลังทั้งหมด |

## แจ้งปัญหาความปลอดภัย

ส่งอีเมลถึง [subforallgod@gmail.com](mailto:subforallgod@gmail.com) ระบุรุ่น ชื่อไฟล์ ค่า SHA-256 ชื่อโปรแกรมที่แจ้งเตือน และข้อความแจ้งเตือน ลบรหัสผ่าน API Key ลิงก์มือถือ QR และข้อมูลส่วนตัวออกก่อนส่ง ไม่ต้องส่งไฟล์ EXE หรือโฟลเดอร์ข้อมูลผู้ใช้

[กลับหน้าคู่มือ](README.md) · [ข้อมูลส่วนบุคคล](PRIVACY.md)
