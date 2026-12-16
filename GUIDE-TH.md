# คู่มือโปรเจกต์ Phishing Email Analysis (ภาษาไทย)

คู่มือนี้พาทำทีละขั้น ตั้งแต่เตรียมเครื่องจนเขียนรายงาน 3 ฉบับ (PHISH-001 ถึง PHISH-003) ลง GitHub
ไม่ต้องเขียนโค้ด ใช้แค่ Text Editor + เว็บไซต์ฟรี + PowerShell คำสั่งเดียว

เวลาที่ใช้โดยประมาณ: อีเมลละ 1.5–3 ชั่วโมง (ครั้งแรกจะช้า เป็นเรื่องปกติ)

---

## 0. กฎความปลอดภัย (อ่านก่อนเริ่ม ห้ามข้าม)

1. **ห้ามเปิดไฟล์ `.eml` ด้วย Outlook, Thunderbird, Windows Mail หรือดับเบิลคลิก** ให้เปิดด้วย VS Code หรือ Notepad++ เท่านั้น (คลิกขวา > Open with)
2. **ห้ามคลิกลิงก์ใด ๆ ในอีเมล** และห้ามคัดลอกลิงก์ไปวางในเบราว์เซอร์ ถ้าจะตรวจลิงก์ ให้ส่งเข้า urlscan.io / VirusTotal เท่านั้น
3. **ห้ามเปิดไฟล์แนบ** (ห้ามดับเบิลคลิก ห้ามแตก zip ห้ามเปิดดู) ตรวจได้แค่ "ค่า hash" เท่านั้น
4. **ห้ามอัปโหลดไฟล์แนบขึ้น VirusTotal** ให้ค้นด้วย hash แทน (ไฟล์ที่อัปโหลดแบบปกติจะถูกแชร์ให้ชุมชนความปลอดภัยเห็น)
5. **ห้ามปิด Windows Defender** และห้ามเพิ่ม exclusion ถ้า Defender กักไฟล์ (quarantine) = เป็นเรื่องปกติและแปลว่าไฟล์อันตรายจริง ให้จดไว้ในรายงาน
6. **Defang ทุก IOC** ก่อนเขียนลงรายงาน/โพสต์ (ดูหัวข้อ 7) เพื่อไม่ให้ใครคลิกโดยไม่ตั้งใจ
7. ทำงานในโฟลเดอร์แยก เช่น `D:\soc-lab\phishing-samples\` และลบไฟล์ตัวอย่างเมื่อทำเสร็จ
8. **ห้าม commit ไฟล์ `.eml` หรือไฟล์แนบขึ้น GitHub** ใส่แค่ลิงก์ไปยังไฟล์ต้นฉบับใน phishing_pot

---

## 1. เตรียมเครื่อง (ครั้งเดียว)

1. ติดตั้ง **VS Code** (https://code.visualstudio.com/) หรือ **Notepad++** (https://notepad-plus-plus.org/)
2. สร้างโฟลเดอร์ `D:\soc-lab\phishing-samples\`
3. เปิดเว็บต่อไปนี้ไว้ใน bookmark:
   - แหล่งตัวอย่าง: https://github.com/rf-peixoto/phishing_pot (โฟลเดอร์ `email`)
   - MXToolbox Email Header Analyzer: https://mxtoolbox.com/EmailHeaders.aspx
   - VirusTotal: https://www.virustotal.com/
   - urlscan.io: https://urlscan.io/
   - CyberChef: https://gchq.github.io/CyberChef/ (ทำงานในเบราว์เซอร์ของเราเอง ไม่ส่งข้อมูลออก)
4. (แนะนำ) สมัครบัญชีฟรีของ urlscan.io และ VirusTotal เพื่อให้เลือกโหมดการมองเห็นและดูประวัติได้สะดวก — สมัครเองนะ ใช้อีเมลส่วนตัวที่ไม่ใช่อีเมลงาน

---

## 2. เลือกอีเมล 3 ฉบับให้หลากหลาย

repo `rf-peixoto/phishing_pot` คือชุดอีเมลฟิชชิงจริงที่เก็บจาก honeypot (ผู้ดูแลแทนที่ที่อยู่เหยื่อด้วย `phishing@pot` แล้ว)

**วิธีดาวน์โหลด (ทีละไฟล์):**
1. เข้า repo > โฟลเดอร์ `email`
2. คลิกชื่อไฟล์ `.eml` ที่สนใจ → GitHub จะแสดงเนื้อหาเป็นข้อความ (อ่านพรีวิวตรงนี้ได้ปลอดภัย)
3. กดปุ่ม **Download raw file** (ไอคอนลูกศรลงมุมขวาบนของไฟล์) → บันทึกลง `D:\soc-lab\phishing-samples\`
4. ถ้า Defender กักไฟล์ทันที = ปกติ ให้เลือกไฟล์อื่น หรือวิเคราะห์ผ่านพรีวิวบน GitHub แทน

**เป้าหมาย: 3 ธีมต่างกัน**

| รายงาน | ธีม | วิธีหาในไฟล์ (ดูจากพรีวิว) |
|---|---|---|
| PHISH-001 | Credential phishing (หลอกเอารหัสผ่าน) | Subject แนว "verify your account", "password expires", "mailbox full" มีลิงก์ไปหน้า login |
| PHISH-002 | Brand impersonation (ปลอมเป็นแบรนด์) | display name เป็นชื่อธนาคาร/บริษัทขนส่ง/streaming/บริษัทไอที แต่โดเมนผู้ส่งไม่ใช่ของแบรนด์ |
| PHISH-003 | Malware delivery (แนบไฟล์อันตราย) | ค้นหาคำว่า `Content-Disposition: attachment` หรือ `filename=` ในไฟล์ |

เคล็ดลับ: ใช้ Ctrl+F บนหน้าพรีวิวหา `filename=` เพื่อหาอีเมลที่มีไฟล์แนบ ส่วนอีเมลที่เป็นข้อความภาษาไม่คุ้น (เช่น โปรตุเกส) ใช้ได้ แต่ภาษาอังกฤษจะเขียนรายงานง่ายกว่า

จดลิงก์ของไฟล์บน GitHub ไว้ใส่ช่อง "Sample source" ในรายงาน

---

## 3. คำนวณ hash ของไฟล์ (ไม่ต้องเปิดไฟล์)

เปิด **PowerShell** (กด Start > พิมพ์ PowerShell) แล้วพิมพ์:

```powershell
Get-FileHash "D:\soc-lab\phishing-samples\ชื่อไฟล์.eml" -Algorithm SHA256
```

คัดลอกค่าในช่อง `Hash` ใส่ในรายงาน (ช่อง "Sample SHA256") — `Get-FileHash` แค่อ่านไบต์ของไฟล์เพื่อคำนวณ ไม่ได้รันหรือเปิดไฟล์

---

## 4. วิเคราะห์ Header (ส่วนบนของไฟล์ ก่อนบรรทัดว่างบรรทัดแรก)

เปิดไฟล์ใน VS Code/Notepad++ แล้วใช้ Ctrl+F หาฟิลด์ต่อไปนี้

### 4.1 From vs Return-Path vs Reply-To

| ฟิลด์ | ความหมาย | สิ่งที่น่าสงสัย |
|---|---|---|
| `From:` | ชื่อ/อีเมลที่ผู้รับเห็น (ปลอมได้ง่ายที่สุด) | ชื่อแสดงเป็น "PayPal" แต่อีเมลเป็น `xyz@random-domain[.]ru` |
| `Return-Path:` | ที่อยู่ที่ใช้รับ bounce (envelope sender) — SPF ตรวจโดเมนนี้ | โดเมนไม่ตรงกับ From |
| `Reply-To:` | ถ้าผู้รับกด Reply จะส่งไปที่นี่ | ต่างจาก From = คนร้ายอยากให้ตอบกลับไปอีกที่ (พบบ่อยใน BEC) |

### 4.2 Received chain และ Originating IP

- บรรทัด `Received:` มีหลายบรรทัด **อ่านจากล่างขึ้นบน**: ล่างสุด = เซิร์ฟเวอร์แรกที่ส่ง, บนสุด = เซิร์ฟเวอร์สุดท้าย (ของผู้รับ)
- **Originating IP** = IP ภายนอกตัวแรก (จากล่าง) ที่ไม่ใช่ IP ภายใน (ภายในคือ `10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`, `127.0.0.1`)
- บางครั้งมีฟิลด์ `X-Originating-IP` หรือ `X-Sender-IP` ช่วยยืนยัน
- จด hostname/IP ของแต่ละ hop ลงตาราง Received chain ในรายงาน
- ข้อควรรู้: header ส่วนล่างอาจถูกปลอมแต่งได้ ให้เชื่อถือ hop ที่เพิ่มโดยเซิร์ฟเวอร์ของผู้รับมากที่สุด

### 4.3 Authentication-Results (SPF / DKIM / DMARC)

ค้นหา `Authentication-Results:` (อาจมี `Received-SPF:` และ `ARC-Authentication-Results:` ด้วย) จะเห็นประมาณนี้:

```
spf=pass (...) smtp.mailfrom=example[.]com
dkim=fail header.d=example[.]com
dmarc=fail (p=REJECT) header.from=bank[.]com
```

| ผลลัพธ์ | แปลว่า |
|---|---|
| `pass` | ผ่านการตรวจ **สำหรับโดเมนที่ถูกตรวจ** (ระวัง: คนร้ายใช้โดเมนของตัวเองก็ pass ได้!) |
| `fail` / `softfail` | เซิร์ฟเวอร์ผู้ส่งไม่ได้รับอนุญาต / ลายเซ็นไม่ถูกต้อง |
| `none` / `neutral` | โดเมนไม่ได้ตั้งค่าไว้ หรือไม่มีข้อสรุป |

**จุดสำคัญ:** ดูว่า domain ที่ pass ตรงกับโดเมนใน `From:` หรือไม่ (นี่คือหลักของ DMARC "alignment")

### 4.4 Message-ID

- รูปแบบ `<ตัวอักษรสุ่ม@โดเมน>` — โดเมนหลัง @ มักเป็นของระบบที่ส่งจริง
- ถ้า From อ้างว่าเป็น Microsoft แต่ Message-ID ลงท้ายด้วยโดเมนแปลก ๆ = หลักฐานเสริมว่าปลอม

### 4.5 ใช้ MXToolbox ช่วย

1. ใน editor คัดลอก **เฉพาะส่วน header** (ตั้งแต่บรรทัดแรกจนถึงบรรทัดว่างบรรทัดแรก) — ไม่ต้องคัดลอก body
2. วางในช่องของ https://mxtoolbox.com/EmailHeaders.aspx แล้วกด Analyze Header
3. เครื่องมือจะจัด header ให้อ่านง่าย แสดงผลตรวจสอบการยืนยันตัวตน และลำดับ relay ของเซิร์ฟเวอร์ — **ถ่าย screenshot** เก็บไว้ (ตัด/เบลออีเมลผู้รับก่อน)
4. เทียบผลกับที่อ่านเองในข้อ 4.1–4.4 แล้วกรอกตาราง Header Analysis + Authentication Results

---

## 5. วิเคราะห์เนื้อหา (Body)

### 5.1 กลลวงทางจิตวิทยา (Social engineering)
มองหาและยกคำสั้น ๆ มาใส่รายงาน:
- **ความเร่งด่วน**: "within 24 hours", "immediately", "final notice"
- **ความกลัว**: "account suspended", "unusual sign-in", "legal action"
- **ผลประโยชน์**: "refund", "you won", "invoice payment"
- **อำนาจ**: อ้างเป็น CEO, ฝ่าย IT, ธนาคาร, สรรพากร
- คำทักทายกว้าง ๆ ("Dear Customer"), ไวยากรณ์ผิด, โลโก้แตก

### 5.2 Link text vs href จริง
ใน HTML ลิงก์อยู่ในรูป:
```html
<a href="https://ลิงก์จริงที่จะพาไป">ข้อความที่ผู้ใช้เห็น</a>
```
- ค้นหา `href=` ใน editor แล้วเทียบ "ข้อความที่เห็น" กับ "ลิงก์จริง" ใส่ตาราง Link text vs real destination
- สังเกต: โดเมนสะกดผิด (`paypa1`), subdomain หลอก (`paypal.com.evil-site.xyz` — โดเมนจริงคือส่วนท้าย `evil-site.xyz`), URL shortener, ลิงก์ไปที่ไฟล์ `.html`/`.php` แปลก ๆ, บริการฝากไฟล์/ฟอร์มฟรี

### 5.3 ถอดรหัส Base64 / Quoted-Printable ด้วย CyberChef
ดูบรรทัด `Content-Transfer-Encoding:` ของแต่ละส่วน (part):

| ค่าที่เห็น | ลักษณะ | Operation ใน CyberChef |
|---|---|---|
| `base64` | ตัวอักษรยาวเป็นก้อน ลงท้ายด้วย `=` | **From Base64** |
| `quoted-printable` | มี `=3D`, `=20`, `=` ท้ายบรรทัด | **From Quoted Printable** |

ขั้นตอน:
1. คัดลอกก้อนข้อความที่เข้ารหัส (ไม่รวม header ของ part) วางในช่อง **Input** ของ CyberChef
2. ลาก operation ที่เหมาะสมไปที่ **Recipe** — ผลจะแสดงในช่อง **Output** (เป็นข้อความ/HTML ให้อ่าน ไม่ได้ถูกเรนเดอร์ จึงปลอดภัย)
3. เพิ่ม operation **Extract URLs** เพื่อดึงลิงก์ทั้งหมดออกมา และ **Defang URL** เพื่อ defang อัตโนมัติ
4. ถ้าไม่แน่ใจว่าเป็น encoding อะไร ลอง operation **Magic**

> ข้อควรระวัง: อย่าบันทึก output ที่เป็น HTML แล้วเปิดในเบราว์เซอร์

---

## 6. ไฟล์แนบ (สำหรับ PHISH-003)

ไฟล์แนบใน `.eml` จะอยู่ในรูป base64 ใต้ part ที่มี `Content-Disposition: attachment; filename="..."`

1. จดข้อมูลจาก header ของ part: `filename=`, `Content-Type:` (สังเกตนามสกุลซ้อน เช่น `invoice.pdf.html`, `.zip`, `.iso`, `.img`, `.lnk`, `.js`, `.htm`)
2. คำนวณ SHA256 โดย **ไม่เปิดไฟล์** — เลือกวิธีใดวิธีหนึ่ง:
   - **วิธี A (ไม่ต้องสร้างไฟล์บนเครื่อง — แนะนำ):** วางก้อน base64 ใน CyberChef > **From Base64** > **SHA2** แล้วตั้ง Size เป็น **256** (ค่าเริ่มต้นของ SHA2 คือ 512 ต้องเปลี่ยน)
   - **วิธี B (PowerShell):** ใน CyberChef ใช้ **From Base64** แล้วกดปุ่ม save output to file บันทึกเป็นชื่อปลอดภัย เช่น `D:\soc-lab\phishing-samples\attachment.bin` (เปลี่ยนนามสกุลเป็น `.bin` กันเผลอดับเบิลคลิก) จากนั้นรัน
     ```powershell
     Get-FileHash "D:\soc-lab\phishing-samples\attachment.bin" -Algorithm SHA256
     ```
     ถ้า **Windows Defender กักไฟล์ทันที = ปกติและคาดไว้แล้ว** ไม่ต้องกู้คืน ให้จดชื่อภัยคุกคามที่ Defender แจ้ง (Windows Security > Virus & threat protection > Protection history) ลงรายงาน แล้วใช้วิธี A แทน
   - ค่า hash ที่ได้จากทั้งสองวิธีต้องตรงกัน
3. นำ SHA256 ไปค้นใน VirusTotal (ช่อง Search) — **อย่าใช้แท็บ File เพื่ออัปโหลด**
4. ถ้า VirusTotal ขึ้น "not found" ก็จดตามจริง (ไม่ได้แปลว่าปลอดภัย)

---

## 7. ตรวจ IOC และวิธี Defang

### 7.1 รวบรวม IOC
ทำรายการ: อีเมลผู้ส่ง, โดเมนผู้ส่ง, originating IP, ทุก URL/โดเมนในเนื้อหา, SHA256 ของไฟล์แนบ

### 7.2 VirusTotal (https://www.virustotal.com/)
- ใช้ช่อง **Search** วาง URL / โดเมน / IP / hash
- จดผลเป็นรูปแบบ `x / y` (จำนวน vendor ที่ตรวจพบว่าอันตราย / ทั้งหมด) และวันที่วิเคราะห์ล่าสุด
- ดูแท็บ Details / Relations / Community ประกอบ

### 7.3 urlscan.io (https://urlscan.io/)
1. วาง URL (แบบ **ยังไม่ defang**) ในช่องสแกน — urlscan จะเปิดลิงก์บนเครื่องของเขา ไม่ใช่เครื่องเรา
2. เปิด **Options** แล้วเลือก visibility เป็น **Unlisted** หรือ **Private** (ห้าม Public)
   - Public = ใครก็ค้นเจอ / Unlisted = ไม่แสดงสาธารณะ แต่ลูกค้า urlscan Pro ที่ผ่านการตรวจสอบเห็นได้ / Private = เห็นเฉพาะเรา (และเปิดได้ผ่านลิงก์ ID)
   - ถ้าตัวเลือกบางอันใช้ไม่ได้โดยไม่ล็อกอิน ให้ล็อกอินบัญชีฟรีก่อน
3. ดูผล: screenshot ของหน้าเว็บ, Verdict, โดเมน/IP ที่หน้าเว็บติดต่อ, หน้า login ปลอมหรือไม่, redirect ไปที่ไหน
4. หน้าเว็บฟิชชิงมักถูกปิดไปแล้ว (เพราะอีเมลเก่า) — ถ้าขึ้น error/404 ก็จดตามจริงว่า "site down at time of analysis"
5. **ห้ามสแกน URL ที่มีอีเมล/ข้อมูลส่วนตัวของเหยื่อฝังอยู่** (เช่น `?email=...`) ให้ลบพารามิเตอร์นั้นก่อน หรือข้ามไป

### 7.4 Defang (ทำให้ลิงก์คลิกไม่ได้)

| ของจริง | Defang แล้ว |
|---|---|
| `https://evil.com/login` | `hxxps://evil[.]com/login` |
| `http://1.2.3.4/a.exe` | `hxxp://1.2.3[.]4/a.exe` |
| `attacker@evil.com` | `attacker[@]evil[.]com` |
| `evil.com` | `evil[.]com` |

- กติกา: `http` → `hxxp`, `.` → `[.]` (อย่างน้อยจุดสุดท้ายของโดเมน/IP), `@` → `[@]`
- ใช้ CyberChef **Defang URL** / **Defang IP Addresses** ช่วยได้
- ใน Markdown ใส่ IOC ไว้ใน backtick (`` ` ``) เพื่อไม่ให้ GitHub ทำเป็นลิงก์อัตโนมัติ
- ค่า hash ไม่ต้อง defang

---

## 8. การ Redact (ปกปิดข้อมูลส่วนตัว)

แม้ phishing_pot จะแทนที่อีเมลเหยื่อด้วย `phishing@pot` แล้ว แต่ให้ตรวจซ้ำเสมอ:
- อีเมล/ชื่อผู้รับ, ชื่อจริงของบุคคลในเนื้อหา, เบอร์โทร, เลขบัญชี → แทนด้วย `[REDACTED]`
- Screenshot: ใช้ Snipping Tool / Paint วาดกล่องทึบ **สีดำเต็ม** ทับ (อย่าใช้เบลอบาง ๆ)
- token/ID ยาว ๆ ใน URL ที่อาจผูกกับเหยื่อ → ตัดเป็น `...[REDACTED]`
- **ไม่** ต้อง redact IOC ของคนร้าย (โดเมน, IP, hash) — แค่ defang

---

## 9. เขียนรายงาน

1. เปิด `PHISH-00X.md` แทนที่ทุก `<fill in>` ด้วยสิ่งที่ **พบจริง** เท่านั้น (ถ้าไม่มีข้อมูลให้เขียน `N/A` หรือ `Not found`)
2. Verdict:
   - **Malicious** = มีหลักฐานชัด (VT ตรวจพบ, หน้า login ปลอม, ไฟล์แนบอันตราย, DMARC fail + ปลอมแบรนด์)
   - **Suspicious** = มีสัญญาณหลายอย่างแต่ยืนยันไม่ได้ (เช่น เว็บปิดไปแล้ว)
   - **Benign** = ไม่พบสิ่งผิดปกติ (ไม่น่าจะเจอใน dataset นี้)
3. MITRE ATT&CK: ลิงก์ = **T1566.002** (Spearphishing Link), ไฟล์แนบ = **T1566.001** (Spearphishing Attachment) — ตรวจที่ https://attack.mitre.org/techniques/T1566/
4. Executive Summary เขียนท้ายสุด 2–3 ประโยค ให้คนที่ไม่ใช่สายเทคนิคเข้าใจ
5. อัปเดตตารางสรุปใน `README.md` (Verdict + Key indicator)
6. Screenshot เก็บในโฟลเดอร์ `images/` แล้วแทรกด้วย `![คำอธิบาย](images/phish-001-mxtoolbox.png)`

---

## 10. Checklist "เสร็จแล้ว" (ทำทุกรายงาน)

- [ ] เปิดไฟล์ด้วย text editor เท่านั้น ไม่คลิกลิงก์ ไม่เปิดไฟล์แนบ
- [ ] ใส่ลิงก์ sample source และ SHA256 ของไฟล์ `.eml`
- [ ] กรอก From / Return-Path / Reply-To / Message-ID พร้อม assessment
- [ ] ตาราง Received chain + ระบุ originating IP
- [ ] ผล SPF / DKIM / DMARC พร้อมคำอธิบายว่าแปลว่าอะไร
- [ ] วิเคราะห์ social engineering (ยกคำสั้น ๆ อย่างน้อย 2 จุด)
- [ ] ตาราง link text vs real href
- [ ] ถอดรหัส base64/quoted-printable (ถ้ามี) ด้วย CyberChef
- [ ] (ถ้ามีไฟล์แนบ) SHA256 + ผล VirusTotal ค้นด้วย hash
- [ ] ตาราง IOC ครบ และ **defang ทุกค่า**
- [ ] urlscan สแกนแบบ Unlisted/Private เท่านั้น
- [ ] Verdict + เหตุผลอย่างน้อย 3 ข้อ + MITRE ATT&CK
- [ ] Recommended Actions (block, purge, reset password, awareness)
- [ ] Detection ideas อย่างน้อย 2 ข้อ
- [ ] Redact ข้อมูลส่วนตัวทั้งในข้อความและ screenshot
- [ ] ไม่มีไฟล์ `.eml` / ไฟล์แนบอยู่ในโฟลเดอร์ที่จะ commit
- [ ] ไม่เหลือ `<fill in>` ในไฟล์ (ใช้ Ctrl+F ตรวจ)
- [ ] อัปเดตตารางใน README.md แล้ว
- [ ] ลบไฟล์ตัวอย่างออกจาก `D:\soc-lab\phishing-samples\` เมื่อเสร็จ

---

## 11. อภิธานศัพท์ (Glossary)

| คำ | ความหมาย |
|---|---|
| **SPF** (Sender Policy Framework) | ระเบียนใน DNS ที่บอกว่า "เซิร์ฟเวอร์/IP ไหนได้รับอนุญาตให้ส่งอีเมลในนามโดเมนนี้" ตรวจกับโดเมนใน Return-Path (envelope sender) |
| **DKIM** (DomainKeys Identified Mail) | ลายเซ็นดิจิทัลที่เซิร์ฟเวอร์ผู้ส่งแนบไว้ใน header เพื่อยืนยันว่าเนื้อหาไม่ถูกแก้ไขและมาจากโดเมนใน `d=` |
| **DMARC** | นโยบายของเจ้าของโดเมนที่ดูว่า SPF หรือ DKIM ผ่าน **และโดเมนตรงกับ From** หรือไม่ ถ้าไม่ผ่านให้ทำอย่างไร (`p=none` / `quarantine` / `reject`) |
| **IOC** (Indicator of Compromise) | ร่องรอยที่ใช้ระบุภัยคุกคาม เช่น โดเมน, URL, IP, อีเมลผู้ส่ง, hash ของไฟล์ |
| **BEC** (Business Email Compromise) | การหลอกทางอีเมลที่ปลอมเป็นผู้บริหาร/คู่ค้า เพื่อให้โอนเงินหรือส่งข้อมูล มักไม่มีลิงก์หรือไฟล์แนบ ใช้ Reply-To ปลอมแทน |
| **Defang** | การดัดแปลง IOC ให้คลิกไม่ได้ เช่น `hxxps://evil[.]com` เพื่อแชร์อย่างปลอดภัย |
| **Originating IP** | IP ของเครื่อง/เซิร์ฟเวอร์ภายนอกตัวแรกที่ส่งอีเมลนี้ |
| **Hash (SHA256)** | "ลายนิ้วมือ" ของไฟล์ ไฟล์เดียวกันได้ค่าเดียวกันเสมอ ใช้ค้นหาไฟล์โดยไม่ต้องเปิด |
| **Spoofing** | การปลอมแปลงผู้ส่ง เช่น ปลอมชื่อหรือที่อยู่ใน From |
| **Quarantine** | การกักไฟล์ของแอนติไวรัส (เช่น Windows Defender) ไม่ให้ถูกเปิดใช้งาน |
