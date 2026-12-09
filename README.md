# The Most Secure Flashdrive — สร้าง Seedphrase และ Sign Transaction (ฉบับปรับปรุง 2026)

> **Don't Trust, Verify.** — E-Learning แบบจับมือทำทีละขั้นตอน โดย **Chollatis Bitcoiner** (Korat Bitcoiner)

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**ภาษา / Language:** [ภาษาไทย](#ภาษาไทย) · [English](#english)

| | บทความ / Article | เว็บหลัก / Main site | GitHub Pages (สำรอง / Mirror) |
|---|---|---|---|
| 🟧 **PART 1** | The Most Secure Flashdrive สำหรับสร้าง Seedphrase และ Sign Transaction | [learning.chontit.win/flashdrive](https://learning.chontit.win/flashdrive) | [chontit.github.io/most-secure-flashdrive](https://chontit.github.io/most-secure-flashdrive) |
| 🟦 **PART 2** | Multisig Wallet ด้วย Flashdrive (ภาคต่อ) | [learning.chontit.win/flashdrive/multisig.html](https://learning.chontit.win/flashdrive/multisig.html) | [chontit.github.io/most-secure-flashdrive/multisig.html](https://chontit.github.io/most-secure-flashdrive/multisig.html) |

---

## ภาษาไทย

### บทความนี้คืออะไร

คู่มือ E-Learning แบบจับมือทำทีละขั้นตอน สำหรับสร้าง **Flashdrive ที่ปลอดภัยที่สุดเท่าที่ทำได้ด้วยตนเอง** สำหรับสร้าง Seedphrase จาก Entropy ทางกายภาพ (โยนเหรียญ/ทอยลูกเต๋า) และใช้เซ็นธุรกรรม (Sign Transaction) แบบ Offline โดยไม่ต้องเชื่อใจตัวสุ่มของอุปกรณ์ใด ๆ

**แนวคิดหลัก:** Flashdrive 1 อัน แบ่งเป็น 3 ส่วน

| ส่วน | หน้าที่ |
|---|---|
| **Tails OS** | ระบบปฏิบัติการแบบ Amnesic บูตจาก Flashdrive ใช้งานแบบ Offline |
| **VAULT** (LUKS + Ext4) | พื้นที่เข้ารหัส เก็บ Sparrow Wallet เครื่องมือ และไฟล์ Wallet |
| **SHARED** (FAT32) | พื้นที่แลกเปลี่ยนไฟล์ (เช่น PSBT) กับคอมพิวเตอร์หลัก |

**การโอนออกใช้ PSBT:** สร้างธุรกรรมบนคอมพิวเตอร์หลัก (Watch-Only) → เซ็น (Sign) บน Tails แบบ Offline → ส่งเข้าเครือข่าย (Broadcast) บนคอมพิวเตอร์หลัก

### ⚠️ คำเตือนก่อนลงมือ

**เลือกไดรฟ์ผิดเพียงครั้งเดียว = ข้อมูลในเครื่องหายถาวร กู้คืนไม่ได้** บทความนี้มีขั้นตอนที่เขียนทับข้อมูลทั้งไดรฟ์ (Flash Tails, ลบ/สร้าง Partition, Format, Erase) ก่อนกดทุกครั้งให้ตรวจ **ขนาดความจุ** และ **ชื่อรุ่น** ให้ตรงกับ Flashdrive ถอดอุปกรณ์เก็บข้อมูลอื่นออกให้หมด และสำรองข้อมูลสำคัญไว้ก่อน — **ไม่แน่ใจ = ห้ามกด**

เนื้อหานี้จัดทำเพื่อการศึกษา ผู้อ่านต้องศึกษาและประเมินความเสี่ยงด้วยตนเองก่อนใช้กับเงินจริง ผู้เขียนไม่สามารถรับผิดชอบความเสียหายที่เกิดจากการใช้งานได้

### สารบัญ

**PART 1 — The Most Secure Flashdrive** ([`index.html`](index.html))

| ส่วน | หัวข้อ |
|---|---|
| — | บทนำ · คำเตือนก่อนลงมือ · เหมาะ / ไม่เหมาะกับใคร |
| 0 | ภาพรวมแนวคิด (Main Concept) |
| 1 | หลักการสร้าง Entropy ที่มีคุณภาพ |
| 2 | ดาวน์โหลด ตรวจสอบ และ Flash Tails OS |
| 3 | บูตเข้า Tails OS และตั้งค่าเบื้องต้น |
| 4 | แบ่ง Partition สำหรับ VAULT (LUKS) และ SHARED |
| 5 | กลับมาที่ระบบปฏิบัติการหลัก ดาวน์โหลดเครื่องมือที่จำเป็น |
| 6 | บูตเข้า Tails และย้ายเครื่องมือเข้า VAULT |
| 7 | สร้าง Seedphrase จาก Entropy |
| 8 | สร้าง Wallet แบบ Single Signature และเก็บไฟล์ Wallet ใน VAULT |
| 9 | ทำ Watch-Only Wallet สำหรับดูยอดและสร้าง Address รับเงิน |
| 10 | สาธิตการโอนออกแบบ PSBT |
| 11 | ข้อห่วงใยของการใช้ Flashdrive และการดูแลรักษา |
| 12 | ก้าวต่อไป Multisig 2-of-3 ด้วย Flashdrive 3 อัน |

**PART 2 — Multisig Wallet ด้วย Flashdrive** ([`multisig.html`](multisig.html)) · แนะนำให้ทำ PART 1 ให้คล่องก่อน

| ส่วน | หัวข้อ |
|---|---|
| 0 | ภาพรวมแนวคิด (Main Concept) — เลือก 1 ใน 3 แนวทาง |
| 1 | ทำความเข้าใจพื้นฐาน Multisig |
| 2 | แนวทางที่ 1: Hardware Wallet 3 อัน |
| 3 | แนวทางที่ 2: แบบผสม Hardware Wallet 2 อัน + Flashdrive |
| 4 | แนวทางที่ 3: Flashdrive ล้วน 3 อัน |
| 5 | เปรียบเทียบข้อดีข้อเสียของแต่ละแบบ |
| 6 | คำแนะนำสำคัญและความเสี่ยงของ Multisig (รวมถึงการเก็บ Output Descriptor ให้ปลอดภัย) |

### ความสามารถของหน้าเว็บ

- ทำตามได้ทั้ง Desktop, Tablet และมือถือ พร้อมเมนูด้านข้างเป็นทางลัดไปยังทุกหัวข้อ
- ติ๊ก **"ทำแล้ว"** ได้ทุกขั้นตอน มีวงแหวนความคืบหน้า และปุ่ม **"ทำต่อจากเดิม"**
- บันทึกความคืบหน้าไว้ในเบราว์เซอร์ของผู้อ่านเท่านั้น (`localStorage`) ไม่มีการส่งข้อมูลออกไปที่ใด
- รองรับธีมมืด / สว่าง, ปรับขนาดตัวอักษร (A− / A+) และคลิกขยายภาพได้
- ปุ่มคัดลอก Fingerprint, ค่า SHA-256 และคำสั่ง
- PART 2 มีตัวเลือก **"แนวทาง"** (แบบ 1 / 2 / 3) ให้นับความคืบหน้าเฉพาะแนวทางที่ลงมือทำ
- เมนู **MISSION SERIES** สลับไปมาระหว่าง PART 1 ⇄ PART 2

### โครงสร้างไฟล์

```
├── index.html          PART 1: The Most Secure Flashdrive
├── multisig.html       PART 2: Multisig Wallet ด้วย Flashdrive
├── Pix/                ภาพประกอบของ PART 1 (ตั้งชื่อตามเลขภาพ เช่น 04-02.png = ภาพ 4-2)
├── Pix-Multisig/       ภาพประกอบของ PART 2
└── README.md
```

ทั้งสองหน้าเป็น HTML ไฟล์เดียว ไม่ต้องใช้ Server-side หรือ Build step ใด ๆ ลิงก์ระหว่างหน้าและภาพทั้งหมดเป็นแบบ Relative path จึงเปิดได้ทันทีเมื่อวางไฟล์ไว้ในโฟลเดอร์เดียวกัน

### วิธีเปิดใช้งาน

- **อ่านออนไลน์:** เว็บหลัก [learning.chontit.win/flashdrive](https://learning.chontit.win/flashdrive) · สำรองบน GitHub Pages [chontit.github.io/most-secure-flashdrive](https://chontit.github.io/most-secure-flashdrive) (ทั้งสองเว็บมีเนื้อหาเดียวกัน แต่ความคืบหน้าที่ติ๊กไว้จะแยกกันตามเว็บที่เปิด)
- **เปิดในเครื่อง:** ดาวน์โหลด Repository นี้ (Code ▸ Download ZIP) แตกไฟล์ แล้วดับเบิลคลิก `index.html`
- **โฮสต์เอง:** คัดลอกไฟล์และโฟลเดอร์ทั้งหมดไปไว้ในโฟลเดอร์เดียวกันบนเว็บเซิร์ฟเวอร์ใดก็ได้ (Apache, Nginx, Docker, GitHub Pages)
- ฟอนต์ Sarabun และ JetBrains Mono โหลดจาก Google Fonts ถ้าไม่มีอินเทอร์เน็ต หน้าเว็บจะใช้ฟอนต์ของเครื่องแทน และยังใช้งานได้ตามปกติ

### เครื่องมือที่ใช้ในบทความ

- [Tails OS](https://tails.net/install/) · [Sparrow Wallet](https://sparrowwallet.com/download/) · BlueWallet ([iOS](https://apps.apple.com/us/app/bluewallet-bitcoin-wallet/id1376878040) / [Android](https://play.google.com/store/apps/details?id=io.bluewallet.bluewallet)) · [Rufus](https://rufus.ie/en/#download) / [balenaEtcher](https://etcher.balena.io/)
- เครื่องมือของผู้เขียน (Open Source): [bip39-generator](https://github.com/chontit/bip39-generator) · [elias-bip39-generator](https://github.com/chontit/elias-bip39-generator) · [d16-entropy-roller](https://github.com/chontit/d16-entropy-roller) · [passphrase-forge](https://github.com/chontit/passphrase-forge)
- เครื่องมือทำความเข้าใจเพิ่มเติม: [learning.chontit.win](https://learning.chontit.win/)

### ตรวจสอบความถูกต้อง (Don't Trust, Verify.)

ไฟล์ใน [Releases](https://github.com/chontit/most-secure-flashdrive/releases) ที่แนบ `SHA256SUMS` และ `SHA256SUMS.asc` ลงนามด้วยกุญแจ OpenPGP ของผู้เขียน

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

ตรวจด้วย Kleopatra (Windows / Tails) หรือ GPG Suite (macOS): นำเข้ากุญแจสาธารณะ ▸ ตรวจว่า Fingerprint ตรงกับด้านบนทุกตัวอักษร ▸ Decrypt/Verify ไฟล์ `SHA256SUMS.asc` ▸ เทียบค่า SHA-256 ของไฟล์ที่ดาวน์โหลดกับใน `SHA256SUMS`

### บทความต้นฉบับ (ปี 2022)

- [How to Flash Drive Sign Transaction: Highly Secure Device](https://rightshift.to/articles/how-to-flash-drive-sign-transaction-highly-secure-device)
- [Multisig Wallet](https://rightshift.to/articles/multisig-wallet)

### ผู้เขียน

**Chollatis Maneewong (ชลธิศ มณีวงษ์) — Korat Bitcoiner** · [learning.chontit.win](https://learning.chontit.win/)

ช่องทางสนับสนุนผู้เขียน (Lightning): `chontit@getalby.com`

<img src="Pix/tip-qr-white.png" width="200" alt="QR Code Lightning Address chontit@getalby.com">

สแกนด้วย Lightning Wallet ใดก็ได้ ⚡

### สัญญาอนุญาต (License)

© 2026 Chollatis Maneewong — บทความ ภาพประกอบ และหน้าเว็บใน Repository นี้ เผยแพร่ภายใต้สัญญาอนุญาต **[Creative Commons แสดงที่มา-ไม่ใช้เพื่อการค้า-อนุญาตแบบเดียวกัน 4.0 สากล (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.th)**

ท่านสามารถคัดลอก แจกจ่าย แปล และดัดแปลงเนื้อหานี้ได้ ภายใต้เงื่อนไข:

- **แสดงที่มา (BY)** — ต้องให้เครดิตผู้เขียน ใส่ลิงก์ไปยังต้นฉบับและสัญญาอนุญาต และระบุว่ามีการดัดแปลงหรือไม่
- **ไม่ใช้เพื่อการค้า (NC)** — ห้ามนำไปขาย หรือใช้ในหลักสูตร สินค้า หรือบริการที่เก็บเงิน
- **อนุญาตแบบเดียวกัน (SA)** — หากแปลหรือดัดแปลง ต้องเผยแพร่ผลงานต่อภายใต้สัญญาอนุญาต CC BY-NC-SA 4.0 เช่นกัน

ตัวอย่างการให้เครดิต: *“The Most Secure Flashdrive” โดย Chollatis Maneewong (learning.chontit.win) — CC BY-NC-SA 4.0*

หากต้องการใช้เพื่อการค้า กรุณาติดต่อผู้เขียน · ซอฟต์แวร์ เครื่องมือ เครื่องหมายการค้า และโลโก้ของผู้อื่นที่อ้างถึงหรือปรากฏในภาพหน้าจอ เป็นของเจ้าของแต่ละราย และไม่อยู่ภายใต้สัญญาอนุญาตนี้ · ข้อความสัญญาอนุญาตฉบับเต็มอยู่ในไฟล์ [`LICENSE`](LICENSE)

---

## English

### What is this?

A hands-on, step-by-step e-learning guide (in Thai) for building **the most secure flashdrive you can make yourself**—a portable offline device for generating a seedphrase from physical entropy (coin flips or dice rolls) and signing transactions without trusting any hardware or software random number generator.

**Core concept:** one flashdrive, three partitions.

| Partition | Purpose |
|---|---|
| **Tails OS** | Amnesic operating system booted from the flashdrive, used offline |
| **VAULT** (LUKS + Ext4) | Encrypted storage for Sparrow Wallet, tools and wallet files |
| **SHARED** (FAT32) | Exchange area for files (e.g. PSBTs) with the everyday computer |

**Spending uses PSBT:** build the transaction on the everyday computer (watch-only) → sign offline on Tails → broadcast from the everyday computer.

### ⚠️ Read before you start

**Selecting the wrong drive once = permanent data loss.** Several steps overwrite an entire drive (flashing Tails, deleting/creating partitions, formatting, erasing). Before every confirmation, check that the **capacity** and **model name** match your flashdrive, unplug every other storage device, and back up your data first — **if in doubt, don't click.**

This material is for educational purposes. Study it and assess the risks yourself before using it with real funds. The author accepts no liability for any loss arising from its use.

### Contents

**PART 1 — The Most Secure Flashdrive** ([`index.html`](index.html))

| Part | Topic |
|---|---|
| — | Introduction · Pre-flight warning · Who this is (not) for |
| 0 | Main concept |
| 1 | Generating good-quality entropy |
| 2 | Download, verify and flash Tails OS |
| 3 | Boot Tails OS and initial setup |
| 4 | Partition the drive: VAULT (LUKS) and SHARED |
| 5 | Back on the everyday OS: download the required tools |
| 6 | Boot Tails and move the tools into VAULT |
| 7 | Generate the Seedphrase from entropy |
| 8 | Create a single-signature wallet and keep the wallet file in VAULT |
| 9 | Watch-only wallet for balances and receive addresses |
| 10 | Spending with PSBT (walkthrough) |
| 11 | Flashdrive caveats and maintenance (incl. erasing before reuse) |
| 12 | Next step: 2-of-3 Multisig with three flashdrives |

**PART 2 — Multisig Wallet with Flashdrives** ([`multisig.html`](multisig.html)) · complete PART 1 first

| Part | Topic |
|---|---|
| 0 | Main concept — pick one of three routes |
| 1 | Multisig fundamentals |
| 2 | Route 1: three hardware wallets |
| 3 | Route 2: hybrid — two hardware wallets + one flashdrive |
| 4 | Route 3: three flashdrives |
| 5 | Comparing the three routes |
| 6 | Key advice and risks of Multisig (incl. storing the Output Descriptor safely) |

### Page features

- Works on desktop, tablet and mobile, with a sidebar menu linking to every section
- A **"Done"** checkbox on every step, a progress ring, and a **"Resume"** button
- Progress is stored only in the reader's own browser (`localStorage`); nothing is sent anywhere
- Dark / light theme, font size (A− / A+), click-to-zoom images
- Copy buttons for fingerprints, SHA-256 values and commands
- PART 2 has a **route selector** (1 / 2 / 3) so progress counts only the chosen route
- A **MISSION SERIES** menu to switch between PART 1 ⇄ PART 2

### Repository layout

```
├── index.html          PART 1: The Most Secure Flashdrive
├── multisig.html       PART 2: Multisig Wallet with Flashdrives
├── Pix/                PART 1 images (named by figure number, e.g. 04-02.png = figure 4-2)
├── Pix-Multisig/       PART 2 images
└── README.md
```

Each page is a single self-contained HTML file: no server-side code and no build step. All links and images use relative paths, so the pages work as soon as the files sit in the same folder.

### How to use

- **Read online:** main site [learning.chontit.win/flashdrive](https://learning.chontit.win/flashdrive) · GitHub Pages mirror [chontit.github.io/most-secure-flashdrive](https://chontit.github.io/most-secure-flashdrive) (same content; ticked progress is saved separately for each site)
- **Open locally:** download this repository (Code ▸ Download ZIP), extract it and double-click `index.html`
- **Self-host:** copy all files and folders into one folder on any web server (Apache, Nginx, Docker, GitHub Pages)
- Fonts (Sarabun, JetBrains Mono) load from Google Fonts; without internet the pages fall back to system fonts and still work normally

### Tools used in the guide

- [Tails OS](https://tails.net/install/) · [Sparrow Wallet](https://sparrowwallet.com/download/) · BlueWallet ([iOS](https://apps.apple.com/us/app/bluewallet-bitcoin-wallet/id1376878040) / [Android](https://play.google.com/store/apps/details?id=io.bluewallet.bluewallet)) · [Rufus](https://rufus.ie/en/#download) / [balenaEtcher](https://etcher.balena.io/)
- The author's open-source tools: [bip39-generator](https://github.com/chontit/bip39-generator) · [elias-bip39-generator](https://github.com/chontit/elias-bip39-generator) · [d16-entropy-roller](https://github.com/chontit/d16-entropy-roller) · [passphrase-forge](https://github.com/chontit/passphrase-forge)
- Interactive learning tools: [learning.chontit.win](https://learning.chontit.win/)

### Verify (Don't Trust, Verify.)

Files in [Releases](https://github.com/chontit/most-secure-flashdrive/releases) that come with `SHA256SUMS` and `SHA256SUMS.asc` are signed with the author's OpenPGP key:

```
Chollatis Maneewong - Bitcoiner <chon_tit@hotmail.com>
Fingerprint: EEFC F3F0 928D 0199 BA7E  56EC 2DB5 4085 AB23 3A47
```

Verify with Kleopatra (Windows / Tails) or GPG Suite (macOS): import the public key ▸ verify that the fingerprint matches the one above character for character ▸ Decrypt/Verify `SHA256SUMS.asc` ▸ compare the SHA-256 checksums of your downloaded files against `SHA256SUMS`.

### Original articles (2022)

- [How to Flash Drive Sign Transaction: Highly Secure Device](https://rightshift.to/articles/how-to-flash-drive-sign-transaction-highly-secure-device)
- [Multisig Wallet](https://rightshift.to/articles/multisig-wallet)

### Author

**Chollatis Maneewong — Korat Bitcoiner** · [learning.chontit.win](https://learning.chontit.win/)

Support the author (Lightning): `chontit@getalby.com`

<img src="Pix/tip-qr-white.png" width="200" alt="Lightning Address QR code: chontit@getalby.com">

Scan with any Lightning wallet ⚡

### License

© 2026 Chollatis Maneewong — the articles, images and web pages in this repository are licensed under **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**.

You may copy, redistribute, translate and adapt this material, under these terms:

- **Attribution (BY)** — credit the author, link to the original and to the license, and indicate if changes were made
- **NonCommercial (NC)** — do not sell it or use it in paid courses, products or services
- **ShareAlike (SA)** — if you translate or adapt it, distribute your work under CC BY-NC-SA 4.0 as well

Example attribution: *“The Most Secure Flashdrive” by Chollatis Maneewong (learning.chontit.win) — CC BY-NC-SA 4.0*

For commercial use, please contact the author. Third-party software, tools, trademarks and logos referenced or shown in screenshots belong to their respective owners and are not covered by this license. The full license text is in [`LICENSE`](LICENSE).
