# 1313310-Cloud-Computing

งานวิชา Cloud Computing (1313310) — repo นี้ตั้งค่าให้ AI agent หลายตัว (Claude Code, Codex, Gemini CLI/Antigravity, Freebuff ฯลฯ) ทำงานร่วมกันได้โดยไม่ชนกัน

## โครงสร้าง

| โฟลเดอร์ | ใช้ทำอะไร |
|---|---|
| `activity/Week-XX/` | กิจกรรมในห้องแต่ละสัปดาห์ |
| `docs/Week-XX/` | สไลด์/เอกสารจากอาจารย์ (agent ห้ามแก้) |
| `lab/Week-XX/` | Lab รายสัปดาห์ (ขั้นตอน + screenshot) |
| `notes/Week-XX/` | สรุป lecture รายสัปดาห์ (อ่านสอบ) |
| `templates/` | template กลาง เช่น `lecture-summary.md` |
| `Mini-Project/` | Mini project ของวิชา |
| `infra/` | ไฟล์ IaC / config (ห้ามมี credentials) |

## การทำงานกับ agent

- กฎทั้งหมดอยู่ใน [`AGENTS.md`](AGENTS.md) ไฟล์เดียว (`CLAUDE.md`, `GEMINI.md` แค่ชี้ไปที่ไฟล์นี้)
- บอร์ดงาน + การล็อกไฟล์อยู่ใน [`TASKS.md`](TASKS.md)
- agent ทำงานบน branch `agent/<ชื่อ>/<งาน>` แล้วเปิด PR — เจ้าของ repo เป็นคน merge เท่านั้น
- สั่งงาน agent ได้เลย เช่น "ทำ T002 ตาม AGENTS.md"
