<div align="center">
  <h1>🤖 Drecov Data-Loss Triage &amp; Recovery Skills</h1>
  <p>
    <b>Structured <code>SKILL.md</code> modules for AI coding &amp; desktop assistants (Claude Code, Codex, Cursor, Gemini / Antigravity).</b><br>
    Equips AI agents with safety-first, non-destructive data-recovery triage guardrails before any disk operation is suggested.
  </p>
  <p>
    <code>7 Modular Agent Skills</code> · <code>Read-Only Triage First</code> · <code>MIT License</code> · <code>Zero Credential Collection</code>
  </p>
</div>

---

## Why These Skills Exist

Generic LLM replies frequently suggest destructive in-place commands (`chkdsk /f`, `fsck -fy`, accepting OS *"Format disk"* popups, or downloading recovery tools straight onto an affected `C:` partition) that **permanently overwrite recoverable user data**.

`drecov-skills` gives AI agents deterministic, safety-first diagnostic procedures grounded in practical data-recovery triage and official [**PandaOffice Drecov**](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills) documentation:

1. **Halt writes immediately** on the affected volume before gathering background context.
2. **Check zero-risk copies first** (Recycle Bin / Trash, cloud 30-day trash & version history, File History, Time Machine local snapshots, and app AutoRecover folders).
3. **Screen for physical hardware faults** (clicking, overheating, `0 B` / `No Media` capacity, repeated disconnects) and stop software scans immediately when hardware is failing.
4. **Enforce strict cross-drive isolation** for both software installation and file export.
5. **Respect privacy & honest recovery boundaries** — never request passwords, license keys, order receipts, or private files, and never promise 100% recovery on overwritten or `TRIM`-cleared storage.

---

## Included Skill Modules (`skills/`)

| # | Skill Module | Purpose & Agent Trigger Scenario |
| :---: | :--- | :--- |
| **01** | **[`data-loss-triage`](skills/data-loss-triage/SKILL.md)** | First-response containment when a user reports deleted files, emptied Trash/Recycle Bin, or formatted media. |
| **02** | **[`storage-device-check`](skills/storage-device-check/SKILL.md)** | Distinguishes readable logical damage from failing HDDs, dead SSD controllers, or overheating USB/SD media. |
| **03** | **[`recovery-feasibility`](skills/recovery-feasibility/SKILL.md)** | Explains recovery factors across HDDs vs. SSD `TRIM`, Quick vs. Full Format, fragmentation, and encryption without false guarantees. |
| **04** | **[`recovery-guidance`](skills/recovery-guidance/SKILL.md)** | Plans a reversible 5-stage recovery workflow with separate destination storage and small-batch sample previews. |
| **05** | **[`file-type-identification`](skills/file-type-identification/SKILL.md)** | Guides local offline 64-byte magic-header checks (`PowerShell` / `xxd`) on duplicate copies to spot misnamed extensions, `165 B` `~$` stubs, or `0x00` blocks. |
| **06** | **[`recovered-file-validation`](skills/recovered-file-validation/SKILL.md)** | Audits restored photos (`1:1` bottom-frame check), `MP4`/`MOV` clips (5-point timeline scrub), Excel workbooks, PDFs, and archives before source media reuse. |
| **07** | **[`drecov-user-guide`](skills/drecov-user-guide/SKILL.md)** | Official product guidance for PandaOffice Drecov on Windows (`v2.1.5.0`) &amp; macOS 11.0+ (`v1.0.0.1`), including macOS Full Disk Access, scan/filter/preview controls, 11 UI languages, and trial/license terms. |

---

## Installation for AI Agents

Copy individual skill directories (or all 7 modules under `skills/`) into your AI assistant's skills directory:

```bash
# Install into Codex skills directory
cp -R skills/* ~/.codex/skills/

# Install into Antigravity / Gemini / Claude Code workspace skills directory
mkdir -p ./.agent/skills && cp -R skills/* ./.agent/skills/
```

### Example Prompt & Skill-Guided Agent Flow

> **User:** *"I accidentally deleted videos from my SD card. What should I do?"*
>
> **Skill-Guided Agent Response:**
> 1. **Stop Writing Immediately (`data-loss-triage`):** Power off the camera, remove the SD card, do not record even one new photo or clip, and slide the card's physical `LOCK` switch downward if present.
> 2. **Check Existing Copies & Context (`recovery-feasibility`):** Ask whether any new footage was recorded after deletion, and check dual-slot backups, mobile camera companion caches, cloud trash, and recent computer imports first.
> 3. **Verify Card Health (`storage-device-check`):** Connect via a dedicated USB card reader (not camera `MTP` cable) and confirm the card displays normal capacity without overheating, disconnecting, or accepting OS *"Format disk"* prompts.
> 4. **Scan, Preview & Validate on a Separate Drive (`drecov-user-guide` + `recovered-file-validation`):** When ready for a read-only scan on Windows or macOS, open **SD Card Recovery** in [PandaOffice Drecov](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills), filter **File Location** (`DCIM`) and **File Type -> Videos**, preview supported clips when available, save recoverable files to a **separate drive** (valid recovery license or credits required to save), and scrub playback from start to end before reusing the card.

---

## Official PandaOffice Resources

- 💿 **[Drecov Official Releases (`PandaOffice/drecov-releases`)](https://github.com/PandaOffice/drecov-releases)** — Verified Windows (`v2.1.5.0`) and macOS 11.0+ (`v1.0.0.1`) installers, `SHA-256` checksums, and 11-language documentation.
- 📘 **[Data Recovery Field Guides (`PandaOffice/data-recovery-guide`)](https://github.com/PandaOffice/data-recovery-guide)** — 12 practical technical guides on SSD `TRIM`, file systems, Windows/macOS recovery, and file validation.
- 🔍 **[File Signature Checker (`PandaOffice/file-signature-checker`)](https://github.com/PandaOffice/file-signature-checker)** — Open-source MIT offline browser &amp; Node.js CLI 64-byte magic-header inspector.
- 🌐 **[Drecov Official Website](https://drecov.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills)** — Product overview, [User Guide](https://drecov.pandaoffice.com/user-guide.html?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills), and [Licensing Plans](https://store.pandaoffice.com/plans/recovery?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills).
- 🛟 **[Customer Support](https://support.pandaoffice.com/support/contact?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills)** — Private technical and order assistance (`support@pandaoffice.com`).

---

<div align="center">
  <sub>Maintained by <a href="https://www.pandaoffice.com/?utm_source=github&utm_medium=referral&utm_campaign=drecov&utm_content=ai_skills"><b>PandaOffice</b></a> · Released under the <a href="LICENSE"><b>MIT License</b></a></sub>
</div>
