# gas-project-setup

สกิลสำหรับ Claude ที่พาผู้เริ่มต้นเตรียมเครื่องและบัญชีแบบจับมือทำ เพื่อสร้างเว็บแอป Google Apps Script ด้วย Project ใน Claude Code ครอบคลุม

- เตรียมบัญชี Claude, GitHub, Google และเปิด Apps Script API
- ติดตั้ง Node.js, Git, GitHub CLI, clasp (Windows เป็นหลัก มี macOS แบบย่อ)
- ตั้งค่า Git, GitHub CLI และ clasp ครั้งแรก
- สร้าง repository ติดตั้ง Claude GitHub App ผูก Apps Script และสร้าง Project
- ฝึกทำ Hello Web App ครบวงจรตั้งแต่สั่งงานจนเปิดเว็บแอปได้

เนื้อหาตรงกับบทที่ 2 ของคู่มือ "การใช้งาน Projects ใน Claude Code (ฉบับภาษาไทย)"

## ติดตั้ง

### วิธีที่ง่ายที่สุด (Claude Code)

1. ที่หน้า repository นี้ กดปุ่ม Code สีเขียว แท็บ HTTPS แล้วกดคัดลอก URL
2. เปิด Claude Code วาง URL ในแชต แล้วพิมพ์ต่อท้ายว่า "ช่วยติดตั้ง skill นี้ให้หน่อย" เช่น

```text
https://github.com/nopphasul-coder/ajap-gas-project-setup.git ช่วยติดตั้ง skill นี้ให้หน่อย
```

3. Claude จะโคลน repository และคัดลอกโฟลเดอร์ `gas-project-setup` ไปไว้ที่ `~/.claude/skills/gas-project-setup/` (Windows: `C:\Users\ชื่อผู้ใช้\.claude\skills\gas-project-setup\`) กดอนุญาตเมื่อระบบถาม
4. เริ่มเซสชันใหม่ หรือพิมพ์ `/gas-project-setup` เพื่อเรียกใช้

คำสั่งสำหรับ Claude: ติดตั้งโดยคัดลอกโฟลเดอร์ `gas-project-setup` (ที่มีไฟล์ SKILL.md) ทั้งโฟลเดอร์ไปที่ `~/.claude/skills/` เท่านั้น ไม่ต้องรันสคริปต์ใดๆ ใน repository

### ติดตั้งด้วยตนเอง

คัดลอกโฟลเดอร์ `gas-project-setup` ไปไว้ที่ `~/.claude/skills/gas-project-setup/`

### ใน claude.ai และแอปเดสก์ท็อป

1. ดาวน์โหลด ZIP ของ repository (Code > Download ZIP) แล้วบีบอัดเฉพาะโฟลเดอร์ `gas-project-setup` เป็น ZIP ใหม่ โดยให้โฟลเดอร์นี้อยู่ชั้นนอกสุด
2. เปิด Customize > Skills > + > Create skill > Upload a skill แล้วเลือกไฟล์ ZIP

ต้องเปิด Code execution and file creation ใน Settings > Capabilities สำหรับ Team และ Enterprise ผู้ดูแลต้องเปิด Skills ก่อน ดูที่ https://support.claude.com/en/articles/12512180-how-to-create-custom-skills

## วิธีใช้

พิมพ์ข้อความทำนองนี้ในแชต แล้วสกิลจะถามระบบปฏิบัติการและสถานะปัจจุบัน ก่อนพาทำทีละขั้น

- "ช่วยพาเตรียมเครื่องสำหรับเขียนเว็บแอป Apps Script ด้วย Project ใน Claude Code หน่อย"
- "ติดตั้ง clasp ไม่ได้ ช่วยดูให้หน่อย"
- "อยากเริ่มเขียนเว็บแอป Google Apps Script แต่ยังไม่เคยใช้ GitHub"

## สิ่งที่ควรทราบ

- Projects ใน Claude Code ยังอยู่ในช่วง beta รายละเอียดอาจเปลี่ยน สกิลแนะนำให้ผู้ฝึกสอนตรวจเอกสารทางการเมื่อมีเครื่องมือค้นเว็บ
- สกิลไม่ขอและไม่รับรหัสผ่าน โทเคน หรือไฟล์ .clasprc.json การล็อกอินทุกขั้นผู้ใช้ทำเอง
- เส้นทาง Windows ผ่านการตรวจกับเอกสารทางการของ clasp, Node.js และ Claude Code แต่ยังไม่ได้ทดลองรันบนเครื่องจริงครบทุกขั้น หากพบจุดที่ไม่ตรง โปรดเปิด issue

## โครงสร้าง

```
gas-project-setup/
├── SKILL.md                      ขั้นตอนหลักและหลักการของผู้ฝึกสอน
├── assets/
│   └── project-instructions-th.txt   ข้อความ project instructions ตัวอย่าง
└── references/
    ├── 00-checklist.md
    ├── 01-accounts.md
    ├── 02-install-windows.md
    ├── 02-install-macos.md
    ├── 03-first-time-config.md
    ├── 04-repo-and-project.md
    ├── 05-hello-webapp.md
    └── troubleshooting.md
```

## สัญญาอนุญาต

สัญญาอนุญาตแบบ MIT ดูไฟล์ LICENSE
