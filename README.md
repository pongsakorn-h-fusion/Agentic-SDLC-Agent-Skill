# Agentic-SDLC-Agent-Skill

ชุด custom agent และ skill สำหรับ GitHub Copilot ที่ใช้พาระบบ back-office จาก BRD หรือ HTML prototype ไปถึงแอปที่มี test, E2E และผลตรวจ security โดยรันบนเครื่องด้วย Copilot CLI หรือ VS Code agent mode กับ license Copilot Business ไม่ต้องใช้ cloud agent หรือ GitHub Actions

agent และ skill ทั้งหมดอยู่ใน `.github/` ชุดเดียว ใช้ได้ทั้งโปรเจกต์ที่เริ่มจาก BRD และที่เริ่มจาก HTML prototype ส่วนที่ต่างกันตามระบบเขียนไว้ใน `copilot-instructions.md` ซึ่งมีตัวอย่าง 2 ระบบใน `examples/`

| Path | มีอะไร |
|---|---|
| `.github/agents/` | custom agent 4 ตัว |
| `.github/skills/` | skill 9 ตัว: 5 ตัวใช้ได้กับทุกโปรเจกต์ อีก 4 ตัวเป็นของ domain ที่มีอนุมัติและ risk matrix |
| `examples/rcsa/copilot-instructions.md` | ตัวอย่างจาก BRD: Risk Register และ RCSA มี 5 role, จำกัดข้อมูลตามสายงาน, risk matrix 5x5, Maker-Checker, admin override, change history แบบ append-only |
| `examples/sales-doc/copilot-instructions.md` | ตัวอย่างจาก HTML prototype: ระบบเอกสารประกอบการขาย มี master data, upload ไฟล์, สิทธิ์ตาม role, history log |

repo นี้ไม่มี `.github/copilot-instructions.md` ที่ root เพราะไม่ได้ตั้งใจให้ Copilot โหลด instruction ของระบบตัวอย่างขณะแก้ไข repo นี้

## วิธีทำงาน

agent แต่ละตัวทำหนึ่ง phase และอ่าน skill ที่เกี่ยวข้องเอง คนตัดสินใจที่ 2 จุด (Gate) และเป็นคน commit ทุก step agent ไม่ได้รับสิทธิ์ `git commit` หรือ `git push`

| Step | Agent | Skill ที่ใช้ | ผลลัพธ์ |
|---|---|---|---|
| 1. Spec | `brd-analyst` | `brd-to-user-story` | `specs/<feature>/spec.md`: user story, AC ที่มีเลข, traceability กลับไปที่ FR ID, open questions |
| Gate 1 | คน | | ตอบ open questions, เช็คหัวข้อ Out of scope ว่าไม่มีอะไรหลุด |
| 2. Implement | default agent | `brd-to-production` หรือ `prototype-to-production` + skill ของ domain | API, SQLite + trigger, UI |
| 3. Test | `test-engineer` | `playwright-e2e` สำหรับ AC ที่ต้องใช้ browser | test ที่ตั้งชื่อตาม AC ID, `reports/test-report.md` |
| 4. Review | `security-reviewer` (read-only) | `audit-log-pdpa-check` | ตาราง finding พร้อม ASVS ID และผล PASS / FAIL |
| Gate 2 | คน | | triage finding ว่าจริงหรือไม่ และเทียบกับ BRD ไม่ใช่กับ skill |
| 5. Fix | default agent | | แก้ตาม finding ที่ยืนยันแล้ว |
| 6. E2E | `test-engineer` | `playwright-e2e` | ผล E2E ราย AC |
| 7. SAST | `owasp-sast` | `owasp-sast-scan` | `reports/owasp-sast-report.md`: ผล scanner, triage, OWASP Top 10 2025, ตาราง ASVS v5.0.0 |

## Agent และ skill

| ชื่อ | ประเภท | ใช้เมื่อ | ทำอะไร |
|---|---|---|---|
| `brd-analyst` | agent | ทุกโปรเจกต์ | เขียน spec จาก BRD หรือ prototype แก้ได้เฉพาะ `specs/` สิ่งที่ต้นทางไม่ได้เขียนให้ไปอยู่ใน Open questions ห้ามเดาเป็น AC |
| `test-engineer` | agent | ทุกโปรเจกต์ | เขียน test ด้วย `node:test` ตาม AC ID ถ้าเจอ bug ให้รายงาน ห้ามแก้ product code |
| `security-reviewer` | agent | ทุกโปรเจกต์ | review แบบ read-only (tools: read, search) ตาม checklist |
| `owasp-sast` | agent | ทุกโปรเจกต์ | รัน SAST บนเครื่องและเขียน report แก้ได้เฉพาะ `reports/` และไฟล์ config ของ ESLint |
| `brd-to-user-story` | skill | ทุกโปรเจกต์ | รูปแบบ US-xx / AC-xx.y, MoSCoW ตาม BRD, ตาราง FR ID ไป US ID |
| `brd-to-production` | skill | เริ่มจาก BRD | สร้างหน้าจอจากตาราง field ของ BRD, ทุก action เป็น REST endpoint ที่ตรวจสิทธิ์และเขียน history ใน transaction เดียวกัน |
| `prototype-to-production` | skill | เริ่มจาก prototype | แปลง prototype HTML เป็น API + DB + UI โดยย้ายการตรวจสิทธิ์จากหน้าจอไปที่ server |
| `rbac-role-matrix` | skill | มีตารางสิทธิ์ตาม role และสายงาน | โหลด `references/role-matrix.csv` ตอน start เป็นฟังก์ชัน `can()` ตัวเดียว, 401 / 403 / 404 ตามกรณี, test สร้างจาก CSV |
| `risk-matrix-grading` | skill | มี risk matrix 5x5 (RCSA) | คำนวณ grade และ level จาก lookup table 25 ช่องที่ server เท่านั้น |
| `maker-checker-workflow` | skill | มี workflow อนุมัติ | state machine Draft / Pending / Approved / Returned, คนส่งอนุมัติงานตัวเองไม่ได้, transition นอกตารางได้ 409 |
| `audit-log-pdpa-check` | skill | ทุกโปรเจกต์ | checklist ของ audit trail, RBAC ฝั่ง server, PDPA และข้อ ASVS ที่ reviewer ต้องดู |
| `playwright-e2e` | skill | ทุกโปรเจกต์ | E2E ด้วย `@playwright/test` ใช้ Chrome ที่มีในเครื่อง (`channel: 'chrome'`) ไม่ต้องดาวน์โหลด browser |
| `owasp-sast-scan` | skill | ทุกโปรเจกต์ | Semgrep + ESLint security + npm audit, triage ทุก finding โดยอ่านโค้ด, ตรวจ anti-pattern ที่ scanner มองไม่เห็น และไล่ checklist ASVS |

### วิธีตรวจ security

ผลจาก scanner อย่างเดียวไม่พอ ใน pilot scanner รายงาน 26 ถึง 28 ข้อต่อรอบ แต่หลัง triage แล้วไม่มีข้อไหนเป็นปัญหาจริง ส่วน finding จริงทั้งหมดมาจาก agent ที่อ่านโค้ดตาม checklist skill จึงแยกการตรวจเป็น 3 ชั้น

1. scanner ที่ผลออกมาเหมือนกันทุกรอบ ได้แก่ Semgrep (`p/owasp-top-ten`, `p/javascript`, `p/nodejsscan`), `eslint-plugin-security` และ `npm audit`
2. anti-pattern ที่ scanner จับไม่ได้ ใช้ `references/security-and-owasp.md` เช่น header (H1-H7), `X-Powered-By` (EX1), rate limit (AP1), log injection (L4), mass assignment (AZ4)
3. checklist ASVS v5.0.0 ใน `references/asvs-v5-checklist.md` 58 ข้อ ส่วนใหญ่เป็น L1/L2 แต่ละข้อมีวิธีตรวจสำหรับ Node/Express และต้องเช็ค header ด้วย `curl -i` กับ server ที่รันอยู่ ข้อที่ขึ้นกับ SSO, session หรือ TLS ให้ใส่ผลเป็น `N/A-stub` ห้ามใส่ pass

ใน pilot เมื่อเพิ่มชั้นที่ 3 finding จริงเพิ่มจาก 5 เป็น 14 ข้อในระบบเอกสารประกอบการขาย และจาก 6 เป็น 10 ข้อใน RCSA ที่จับได้เพิ่มเช่น `X-Powered-By`, ไม่มี `Cache-Control: no-store`, log injection และ id ที่ส่งเป็น array แล้วผ่านการตรวจ แต่ step 7 ใช้ 12 ถึง 15 AI credits จากเดิมราว 2 credits เพราะ Copilot Fusion เลือก gpt-6.1-terra แทน gpt-6-luna และ agent เรียก tool 45 ถึง 59 ครั้ง

agent review ให้ผลไม่เหมือนกันทุกรอบ ใน pilot สองรอบที่รันกับโค้ดเดียวกันให้ severity และหมวด OWASP ต่างกันบางข้อ ใช้ผลนี้ช่วยคนตรวจได้ แต่ไม่ใช้แทน VA / pentest ก่อน go-live และไม่ควรสรุปว่าแอป "ผ่าน ASVS" จาก report นี้ เพราะเจ้าของระบบต้องเลือกระดับเป้าหมาย (L1 / L2) เอง

## วิธีใช้

1. copy โฟลเดอร์ `.github/` ไปไว้ที่ root ของ repo โปรเจกต์ (Copilot อ่าน `.github` จาก root เท่านั้น) ลบ skill ของ domain ที่ไม่ได้ใช้ออก เช่น โปรเจกต์ที่ไม่มีอนุมัติไม่ต้องมี `maker-checker-workflow` และ `risk-matrix-grading`
2. copy ไฟล์ตัวอย่างที่ใกล้เคียงที่สุดจาก `examples/` ไปเป็น `.github/copilot-instructions.md` แล้วแก้ scope, role, ชื่อตาราง history, stack และ path ของ BRD หรือ prototype ให้ตรงกับโปรเจกต์ agent `security-reviewer` และ `test-engineer` อ่านไฟล์นี้เพื่อดูว่าโปรเจกต์มี feature ไหนบ้าง
3. แก้ไฟล์ที่เป็นตัวอย่าง
   - `.github/skills/rbac-role-matrix/references/role-matrix.csv` เป็น**ข้อมูลตัวอย่าง** ให้แทนด้วยตารางสิทธิ์จาก BRD จริง โดยใช้คอลัมน์และรหัสค่าเดิม (Y, N, OWN_DEPT, OWN_RECORD, OWN_DEPT_NOT_SELF, Y_REMARK, OWN_RECORD_DRAFT)
   - `risk-matrix-grading` อ่าน `docs/brd/risk-matrix.csv` ที่ไม่ได้อยู่ใน repo นี้ ต้องสร้างเองให้มี 25 แถว (likelihood, impact, level) ถ้ายังไม่มี matrix จริงให้ใส่คำว่า PLACEHOLDER ในไฟล์
4. เตรียมเครื่อง: Node.js 24, Google Chrome และ `uv` (ใช้ `uvx semgrep` ไม่ต้องติดตั้งแบบ global)
5. รันทีละ step แล้ว commit เองหลังแต่ละ step

ตัวอย่างบน Copilot CLI:

```bash
# Step 1: spec (เขียนไฟล์ได้ แต่รัน shell ไม่ได้)
copilot -p "Write the spec for the risk register module from docs/brd/ to specs/risk-register/spec.md" \
  --agent brd-analyst --model auto --max-ai-credits 40 \
  --allow-tool write --deny-tool shell --no-ask-user --share logs/step1.md

# Step 7: SAST + ASVS (agent สตาร์ต server เองเพื่อตรวจ header แล้วปิดเมื่อเสร็จ)
copilot -p "Run a local SAST, OWASP Top 10 2025 and OWASP ASVS v5.0.0 review of this application following your agent instructions and the owasp-sast-scan skill, including every row of references/asvs-v5-checklist.md. For the HTTP checks start the app with PORT=3211 and a temporary DB_PATH, and stop it when done. Write reports/owasp-sast-report.md." \
  --agent owasp-sast --model auto --max-ai-credits 40 --allow-all-tools \
  --deny-tool 'shell(git push)' --deny-tool 'shell(git commit)' --no-ask-user --share logs/step7.md
```

`--model auto` ใช้ Copilot Fusion ซึ่งเลือก model ให้ทีละ session ตามความซับซ้อนของงาน ค่าใช้จ่ายแต่ละรอบจึงไม่เท่ากัน ใส่ `--max-ai-credits` ทุกคำสั่งเพื่อจำกัดเพดาน

บน VS Code ให้เลือก agent จาก dropdown ใน Chat view และเลือก model เป็น Auto รอให้หน้าต่างโหลดเสร็จก่อนส่ง prompt ใน pilot พบว่าถ้าส่งเร็วเกินไป VS Code จะไม่ใช้ custom agent และไม่มีคำเตือน ควรปิด `chat.tools.autoApprove` ด้วย เพื่อให้เห็นว่า agent ขออนุมัติทำอะไรบ้าง

## ใช้คู่กับ GitHub Spec Kit

agent ชุดนี้ใช้ร่วมกับ [Spec Kit](https://github.com/github/spec-kit) ได้ `specify init` เพิ่ม skill `speckit-*` 9 ตัวและโฟลเดอร์ `.specify/` โดยไม่แก้ไฟล์ใน `.github/` เดิม (ทดสอบกับ v1.5.1 บน repo ที่มี agent และ skill ชุดนี้อยู่แล้ว) ใช้ `/speckit-specify` แทน `brd-analyst` ได้ และควรย้าย NFR ของ BRD ไปไว้ใน `.specify/memory/constitution.md` เพื่อให้ทุก plan ถูกตรวจกับรายการเดียวกัน ส่วน skill ของ domain (`rbac-role-matrix`, `maker-checker-workflow`, `risk-matrix-grading`) ยังใช้ตอน implement เหมือนเดิม

macOS (ทดสอบแล้ว)

```bash
brew install uv                    # หรือ curl -LsSf https://astral.sh/uv/install.sh | sh
uv tool install specify-cli==1.5.1
specify version
cd <project>
specify init --here --force --integration copilot
copilot skill list | grep speckit  # ต้องเห็น 9 ตัว
```

Windows (ตาม docs ของ Spec Kit และ uv ยังไม่ได้ทดสอบบนเครื่อง Windows)

```powershell
winget install --id=astral-sh.uv -e
winget install --id Microsoft.PowerShell --source winget   # script ของ Spec Kit ต้องใช้ PowerShell 7+
# เปิด terminal ใหม่ (pwsh)
uv tool install specify-cli==1.5.1
specify version
cd <project>
specify init --here --force --integration copilot --script ps
copilot skill list | Select-String speckit
```

`--force` จำเป็นเพราะโฟลเดอร์มีไฟล์อยู่แล้ว ถ้าเครื่อง Windows ลง PowerShell 7 ไม่ได้ให้ใช้ `--script py` ถ้าไม่มี Python 3.11+ uv จะโหลดให้ตอน install แต่เครื่องต้องออก PyPI ได้ หลัง init ให้ commit `.github/skills/speckit-*` และ `.specify/` เพื่อให้ทั้งทีมใช้คำสั่งชุดเดียวกัน

## ข้อควรระวัง

- สิทธิ์ของ agent ใน VS Code กำหนดได้แค่ `tools` ใน agent profile ไม่มี `--deny-tool` แบบ CLI
- ถ้ามี agent ระดับ org ชื่อเดียวกัน (เช่น `security-reviewer`) จะเกิดชื่อซ้ำ ควรเติม prefix ให้ชื่อ agent ของโปรเจกต์
- skill ที่เขียนผิด agent ก็ทำผิดตาม ใน pilot finding ทั้ง 2 ข้อที่ Gate 2 มาจาก skill ที่ขัดกับ BRD ไม่ได้มาจากโค้ด ควร review skill เหมือน review โค้ด
- prompt และโค้ดที่ agent อ่านถูกส่งไปประมวลผลที่ Copilot ใช้ข้อมูล mock เท่านั้น

## อ้างอิง

GitHub Copilot

- [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)
- [Agent skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)
- [Creating custom agents](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-custom-agents)
- [Custom agents configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration)
- [About GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli)
- [Using GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
- [About GitHub Copilot auto model selection (Copilot Fusion)](https://docs.github.com/en/copilot/concepts/auto-model-selection)
- [VS Code: Custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
- [VS Code: Custom agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)
- [VS Code: Agent skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills)
- [Agent Skills specification](https://agentskills.io/specification)

Spec Kit

- [github/spec-kit](https://github.com/github/spec-kit) และ [Installation guide](https://github.github.io/spec-kit/installation.html)
- [specify-cli บน PyPI](https://pypi.org/project/specify-cli/)
- [uv: Installation](https://docs.astral.sh/uv/getting-started/installation/)
- [Installing PowerShell on Windows](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows)

Security

- [OWASP ASVS v5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/en) และ [หน้าโครงการ OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [github/awesome-copilot: security-and-owasp.instructions.md](https://github.com/github/awesome-copilot/blob/main/instructions/security-and-owasp.instructions.md) (ต้นทางของ `references/security-and-owasp.md`)
- Semgrep rulesets: [p/owasp-top-ten](https://semgrep.dev/p/owasp-top-ten), [p/javascript](https://semgrep.dev/p/javascript), [p/nodejsscan](https://semgrep.dev/p/nodejsscan)
- [eslint-plugin-security](https://github.com/eslint-community/eslint-plugin-security)
- [npm audit](https://docs.npmjs.com/cli/commands/npm-audit)
- [Helmet](https://helmetjs.github.io/)
- [สำนักงานคณะกรรมการคุ้มครองข้อมูลส่วนบุคคล (PDPC)](https://www.pdpc.or.th/)

Runtime และ test

- [Node.js `node:sqlite`](https://nodejs.org/api/sqlite.html)
- [Node.js `node:test`](https://nodejs.org/api/test.html)
- [SQLite CREATE TRIGGER](https://www.sqlite.org/lang_createtrigger.html)
- [Playwright: Getting started](https://playwright.dev/docs/intro) และ [Web server](https://playwright.dev/docs/test-webserver)
- [uv: Using tools (uvx)](https://docs.astral.sh/uv/guides/tools/)
- [MoSCoW method](https://en.wikipedia.org/wiki/MoSCoW_method)

## License ของไฟล์ที่นำมาใช้

- `references/security-and-owasp.md` มาจาก github/awesome-copilot ภายใต้ MIT License
- `references/asvs-v5-checklist.md` ย่อมาจาก OWASP ASVS v5.0.0 ภายใต้ CC BY-SA 4.0 โดยใช้เลขข้อและ level ตามต้นฉบับ แต่ย่อข้อความให้สั้นลง
