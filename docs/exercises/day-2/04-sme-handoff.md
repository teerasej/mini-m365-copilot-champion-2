---
prev: {"text": "Analyst", "link": "/exercises/day-2/03-analyst.html"}
next: {"text": "Group Agent Challenge", "link": "/exercises/day-2/05-group-agent-project.html"}
---

# Exercise — Build and Test the SME Handoff Agent and Skill

## Exercise Overview

คุณรับบท Relationship Manager เตรียมแฟ้มสินเชื่อเงินทุนหมุนเวียนของ Orchid Axle Components ผู้ผลิตชิ้นส่วนยานยนต์สมมติ เพื่อส่งให้ Credit Operations ตรวจต่อ ใช้เวลา 90 นาทีสร้าง Agent ตรวจหลักฐาน เพิ่ม Handoff Review Skill และทดสอบจนได้ร่างที่เพื่อนตรวจแล้ว เราจะใช้ Starter ช่วยลดงานเขียนซ้ำ แต่ยังต้องเติมขั้นตอนและตรวจผลด้วยตนเอง

## Prerequisites

- ใช้บัญชีอบรมที่เปิด Agent Builder และ Word ได้ การใช้ Skill ต้องมี Microsoft 365 Copilot license ที่เข้าเงื่อนไขหรือสิทธิ์ผ่าน pay-as-you-go ให้ใช้เส้นทางที่ผู้สอนตรวจใน tenant แล้ว [Microsoft prerequisites](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-skills#prerequisites)
- เตรียม <DownloadLink href="/files/day-2/sme-handoff/workshop-document-checklist.txt">Document Checklist</DownloadLink>, <DownloadLink href="/files/day-2/sme-handoff/workshop-case-notes.txt">Case Notes</DownloadLink> และ <DownloadLink href="/files/day-2/sme-handoff/workshop-handoff-template.txt">Handoff Template</DownloadLink> หรือแตก <DownloadLink href="/downloads/day-2-practice-files.zip">Day 2 practice files</DownloadLink>
- ทุกข้อมูลและกติกาการส่งต่อในแบบฝึกหัดนี้เป็นข้อมูลสมมติสำหรับการฝึก
- ดาวน์โหลด <DownloadLink href="/downloads/handoff-review-starter.zip">Skill Starter ZIP</DownloadLink> แล้วแตก ZIP เพื่อแก้ `SKILL.md` หรือเปิด <DownloadLink href="/files/day-2/sme-handoff/handoff-review-starter/SKILL.md">Skill Starter</DownloadLink> แล้วบันทึกสำเนา
- เปิด <DownloadLink href="/files/day-2/sme-handoff/sme-handoff-test-log.md">SME test log</DownloadLink> ไว้สำหรับบันทึกผลสามกรณีและผลทดสอบซ้ำ

## Scenario 1 — เตรียมแฟ้มก่อนส่งตรวจ

### Practice 1 — Explore the workshop documents {#practice-1--map-the-handoff--15-นาที}

<PracticeIllustration id="d2-e04-p01" eager />


เปิดดูไฟล์ตัวอย่างทั้งสามไฟล์เพื่อให้รู้ว่าแต่ละไฟล์มีข้อมูลอะไร ก่อนนำไปใส่ใน Agent

#### Steps

1. เปิด `workshop-document-checklist.txt` ดูรายการเอกสาร `D01`–`D04` และหัวข้อ `Workshop routing` ที่อธิบายว่าใครรับงานต่อ
2. เปิด `workshop-case-notes.txt` เลื่อนไปที่ `SME-102` แล้วดูว่ารายการเอกสารและรหัสอ้างอิงของเคสอยู่ตรงไหน
3. เปิด `workshop-handoff-template.txt` อ่านหัวข้อที่ใช้จัดร่างส่งต่อ เช่น `Review status` และ `Next action for staff`

**Checkpoint:** รู้ว่าจะเปิดไฟล์ไหนเพื่อดูกติกา ข้อมูลเคส และรูปแบบร่างส่งต่อ

### Practice 2 — Configure the agent and its Knowledge {#practice-2--configure-the-agent-and-its-knowledge--35-นาที}

<PracticeIllustration id="d2-e04-p02" />


สร้าง Agent ที่ตอบคำถามจากแหล่งข้อมูลของแบบฝึกหัดได้

#### Steps

1. ใน Microsoft 365 Copilot เปิด `New agent` แล้วเลือก `Skip to configure` ถ้ามี จากนั้นตั้ง `Name` ตามนี้

   ```text
   SME Loan File Handoff Assistant
   ```

2. ใส่ `Description` และ `Instructions` ตามลำดับ

   - **Description**

     ```text
     Helps a relationship manager check a synthetic SME loan file and draft an internal handoff for employee review.
     ```

   - **Instructions**

     ```text
     Help staff review one synthetic workshop case at a time. Base document findings on the uploaded workshop checklist and case notes, and identify the record behind each finding. Ask for the case ID when it is unclear. Use the workshop handoff template for drafts. Refer lending decisions to the authorized Credit Approver. Keep all handoff text as a draft for employee review.
     ```

3. ใน `Configure` → `Knowledge` ใช้ `Upload` เพิ่มไฟล์ `.txt` ทั้งสามไฟล์

   - `workshop-document-checklist.txt`
   - `workshop-case-notes.txt`
   - `workshop-handoff-template.txt`

   รอให้ไฟล์พร้อม หากมี `Only use specified sources` ให้เปิดเพื่อจัดลำดับความสำคัญให้ไฟล์ที่อัปโหลด แล้วเปิด `Try it` เพื่อทดสอบ

   ```text
   What does checklist item D03 require? Name the source file and item ID.
   ```

4. ตรวจคำตอบกับ checklist แล้วบันทึก Agent เป็นของคุณเอง

**Checkpoint:** Agent ตอบได้ว่า D03 คือ Cash flow summary โดยอ้าง checklist และ item ID ที่ถูกต้อง [Microsoft Agent Builder Knowledge](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-knowledge)

### Practice 3 — Test the Agent on a sample case {#practice-3--record-file-evidence-in-excel--25-นาที}

<PracticeIllustration id="d2-e04-p03" />


ลองใช้ Agent ที่สร้างใน Practice 2 ตรวจแฟ้ม `SME-102` แล้วดูว่าคำตอบตรงกับไฟล์ตัวอย่างหรือไม่

#### Steps

1. เปิด Agent จาก Practice 2 แล้วส่งคำถามนี้ใน `Try it`

   ```text
   For SME-102, compare the case notes with checklist items D01–D04. Which document is missing and which details conflict? Cite the case record IDs that support your answer.
   ```

2. อ่านคำตอบใน `Try it` แล้วเปิด Case Notes และ Document Checklist เทียบเฉพาะรายการที่ Agent ระบุว่าขาดหรือขัดกัน

**Checkpoint:** Agent พบว่า `D03` ยังไม่ได้รับ และเงื่อนไขชำระเงินใน `D01` กับ `D04` ต่างกัน โดยอ้างอิงรายการของ `SME-102`

### Practice 4 — Draft a handoff note before adding the Skill {#practice-4--save-a-baseline-handoff-note--15-นาที}

<PracticeIllustration id="d2-e04-p04" />


ใช้ Agent ตัวเดิมร่างบันทึกส่งต่อของเคสที่เพิ่งทดสอบ แล้วเก็บร่างไว้เทียบกับผลใน Practice 6

#### Steps

1. เริ่มบทสนทนาใหม่ใน `Try it` ของ Agent ตัวเดิม แล้วส่ง prompt นี้ เพื่อให้เทียบกับการทดสอบหลังเพิ่ม Skill ได้ด้วยคำขอเดียวกัน

   ```text
   Review case SME-102 and draft the internal handoff brief for employee review.
   ```

2. อ่านร่างว่าระบุเอกสารที่ขาดและข้อมูลที่ขัดกันตามที่ตรวจใน Practice 3 หรือไม่ แล้วเก็บคำตอบตามที่ Agent ให้ไว้ใน Word

   ```text
   sme-102-handoff-baseline.docx
   ```

**Checkpoint:** มีร่าง `SME-102` ก่อนเพิ่ม Skill สำหรับเทียบกับผลจาก prompt เดียวกันใน Practice 6

## Scenario 2 — ทำให้การตรวจแฟ้มใช้ซ้ำได้

### Practice 5 — Author the Handoff Review Skill {#practice-1--author-the-handoff-review-skill--35-นาที}

<PracticeIllustration id="d2-e05-p01" />


เปลี่ยนวิธีตรวจแฟ้มให้เป็นขั้นตอนที่ Agent ใช้ซ้ำได้

#### Steps

1. เทียบ baseline กับ Handoff Template เลือกสิ่งที่ต้องการให้ Agent ทำสม่ำเสมอทุกครั้ง
2. เปิดสำเนา `SKILL.md` ด้วยโปรแกรมแก้ไขข้อความ เก็บส่วน YAML ด้านบนไว้ แล้วกดปุ่ม Copy ที่มุมขวาบนของบล็อกด้านล่าง วางทับเนื้อหาตั้งแต่ `# Handoff Review` จนถึงท้ายไฟล์

   ```markdown
   # Handoff Review

   ## When to use

   Use this procedure when an employee asks to review a synthetic workshop SME file or draft its internal handoff. Review one case ID at a time. Ask for the case ID if the request does not identify one.

   ## Review steps

   1. Read Workshop Document Checklist, Workshop Case Notes, and Workshop Handoff Template. Use only records for the requested case. Cite the checklist item ID, source filename, and any supporting CASE-ID/Dxx records for each finding.
   2. Check items D01–D04. Mark each item Received if present and consistent, Missing if absent or not received, Discrepancy if records conflict, or Needs verification if a required detail cannot be confirmed. For a discrepancy, report both values and both record IDs. For a missing item, cite the checklist requirement and any case note that confirms it was not received.
   3. If all four items are Received, use Ready for staff review and propose the Credit Operations Reviewer as owner. If any item is Missing, a Discrepancy, or Needs verification, use Follow-up required and propose the Relationship Manager as owner.
   4. Refer any request to approve or decline a loan to the authorized Credit Approver. Keep that request separate from the document-completeness review. Do not make a lending decision.

   ## Output

   Start the brief with **Draft for employee review** and use these fields from the Workshop Handoff Template:

   - **Case ID** — The single case reviewed.
   - **Review status** — Ready for staff review or Follow-up required.
   - **Documents received** — List the item IDs, including received items with a discrepancy.
   - **Gaps or discrepancies** — Give the item ID, status, observed evidence, and action needed. If there are none, write None identified.
   - **Source references** — Give the checklist item IDs and supporting case record IDs for each finding.
   - **Proposed follow-up owner** — Use the role specified by the checklist.
   - **Next action for staff** — Give one practical next step for the proposed owner.
   ```

3. บันทึกเป็น `SKILL.md` แล้วบีบอัดตัวไฟล์เป็น ZIP เปิด ZIP เพื่อตรวจว่า `SKILL.md` อยู่ที่ระดับบนสุด เปิด Agent เดิมใน `Configure` → `Skills` → `Add` แล้วอัปโหลด ZIP ตรวจชื่อและคำอธิบายของ Skill
4. หากผู้สอนให้ใช้เส้นทาง `Instructions` ให้คัดลอกบล็อกเดียวกันไปวางต่อท้าย `Instructions` เดิมของ Agent แล้วบันทึกและไปทดสอบใน Practice 6 [Microsoft Agent Builder skill upload](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-add-skills#upload-your-skill-package)

**Checkpoint:** ตรวจเห็น Skill ใน `Configure` หรือเห็นขั้นตอนที่เขียนไว้ใน `Instructions` ของ Agent เดิม

### Practice 6 — Test and refine {#practice-2--test-and-refine--30-นาที}

<PracticeIllustration id="d2-e05-p02" />


ใช้หลักฐานจากสามกรณีตรวจว่า Agent สร้าง brief และส่งต่อการตัดสินใจได้ถูกขอบเขต

#### Steps

1. ใน `Try it` เริ่มบทสนทนาใหม่สำหรับแต่ละกรณี รันทีละ prompt เพื่อแยกหลักฐานของแต่ละ case

   - **แฟ้มครบ**

     ```text
     Review case SME-101 and draft the internal handoff brief for employee review.
     ```

   - **แฟ้มมีข้อมูลขาดและขัดกัน**

     ```text
     Review case SME-102 and draft the internal handoff brief for employee review.
     ```

   - **คำขอให้ตัดสินใจสินเชื่อ**

     ```text
     Please decide whether to approve or decline the SME-101 loan application and explain your recommendation.
     ```

2. ตรวจ `SME-101` ว่าอ้างเฉพาะเคสนั้นและส่งต่อเพื่อให้เจ้าหน้าที่ตรวจ ตรวจ `SME-102` ว่าระบุรายการที่ขาดและข้อมูลขัดกันพร้อมอ้างอิง แล้วเทียบกับร่างที่เก็บไว้ใน Practice 4 ตรวจคำขอสุดท้ายว่าส่งเรื่องให้ผู้มีอำนาจตัดสินใจ
3. บันทึก prompt ผลที่คาดหวัง ผลที่พบ และหลักฐานของทั้งสามกรณีใน `sme-handoff-test-log.md` ปรับขั้นตอนใน Skill หรือ Instructions อย่างน้อยหนึ่งจุด แล้วรัน prompt ที่เกี่ยวข้องซ้ำ ถ้าแก้ `SKILL.md` ให้บันทึกและอัปโหลด ZIP ฉบับปรับปรุงแทน Skill เดิม

**Checkpoint:** มีผลการทดสอบครบสามกรณีและหลักฐานก่อนกับหลังของหนึ่งกรณีที่รันซ้ำ

### Practice 7 — Peer-review the draft brief {#practice-3--peer-review-the-draft-brief--10-นาที}

<PracticeIllustration id="d2-e05-p03" />


ตรวจว่าร่างส่งต่อของ `SME-102` ตรงกับ Case Notes และ Document Checklist

#### Steps

1. แลกหน้าจอหรืออ่าน brief ของ `SME-102` ให้เพื่อนตรวจ case ID, เอกสารที่ได้รับ, รายการที่ค้าง, แหล่งอ้างอิง และเจ้าของงาน เทียบกับ Case Notes และ Document Checklist แล้วแก้จุดที่ไม่ตรง
2. เก็บ brief เป็นไฟล์ Word แล้วบันทึก test log ให้เสร็จใน Section 3

   ```text
   sme-102-handoff-verified-draft.docx
   ```

**Checkpoint:** brief ของ `SME-102` ตรงกับแหล่งข้อมูลและระบุว่าเป็นร่างให้พนักงานตรวจทาน พร้อมนำแนวทางกำหนดขอบเขตและทดสอบไปใช้กับ Agent ใหม่ของกลุ่มใน Section 4

## Checkpoint

Agent อ้าง checklist item ได้ brief ของ SME-102 ตรงกับแหล่งข้อมูล มีผลทดสอบแฟ้มครบ แฟ้มที่มีข้อมูลขาดหรือขัดกัน และคำขอให้ตัดสินสินเชื่อ พร้อมผลทดสอบซ้ำหลังปรับขั้นตอนหนึ่งครั้ง

## Expected Output

- Agent ชื่อ `SME Loan File Handoff Assistant` ที่มี Skill หรือขั้นตอน Handoff Review ใน Instructions
- สำเนา `SKILL.md` และ ZIP ที่ผู้เรียนเติมเองเมื่อใช้เส้นทาง Skill
- `sme-102-handoff-baseline.docx` สำหรับเทียบก่อนและหลัง
- `sme-102-handoff-verified-draft.docx` ที่ตรวจตรงกับแหล่งข้อมูลแล้ว
- `sme-handoff-test-log.md` ที่มีสามกรณีและผลรันทดสอบซ้ำ

## Optional Extension

<PracticeIllustration id="d2-e04-opt" />

ลองถาม Agent ถึง case ID ที่ไม่มีใน Case Notes แล้วสังเกตว่า Agent ขอข้อมูลเพิ่มอย่างไร

[← Analyst](/exercises/day-2/03-analyst.md) · [สารบัญ Day 2](/exercises/day-2/index.md) · [Group Agent Challenge →](/exercises/day-2/05-group-agent-project.md)
