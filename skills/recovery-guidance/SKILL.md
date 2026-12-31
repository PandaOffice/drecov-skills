---
name: recovery-guidance
description: Provides a safe, reversible, step-by-step DIY data-recovery workflow enforcing cross-drive isolation, broad-to-narrow filtering, sample previewing, and separate-drive export.
---

# Safe DIY Data-Recovery Workflow (`recovery-guidance`)

Use this skill once zero-risk backups have been checked and `storage-device-check` confirms the affected drive or memory card is physically stable and readable.

## Non-Negotiable Isolation Rules

1. **Two Distinct Physical Drives Required:**
   - **Software Installation:** Never download or install recovery software onto the affected partition.
   - **File Export Destination:** Never save recovered files back onto the same partition—or onto another partition on a failing physical disk—until recovery and verification are 100% finished. If the user currently has only one single-partition drive and no external USB/HDD, tell them to **pause and obtain a separate USB drive first**.
2. **Read-Only Source Handling:** Do not rename, delete, defragment, format, or run file-system repair utilities on the source volume during recovery.

## Reproducible 5-Stage Recovery Procedure

### Stage 1: Workspace Preparation
- Confirm free space on the **separate destination drive** exceeds the expected size of the missing files (ideally `1.5x–2x` when recovering large photo/video shoots to allow room for duplicate scan candidates).
- Create two clean folders on the destination drive: `01_Sample_Check` and `02_Verified_Export`.

### Stage 2: Target Selection & Initial Scan
- Connect removable media cleanly (use a dedicated USB card reader for SD/microSD cards with the physical `LOCK` tab engaged when available).
- Select the exact affected partition, drive, or targeted folder location in a read-only recovery utility and complete the initial scan.

### Stage 3: Broad-to-Narrow Search Strategy
- **Inspect Directory Structure First (`File Location`):** Check original folder paths (`DCIM`, `Users`, `Trash` / `Recycle Bin`, `UnSaved Files`) where filenames and multi-fragment extent pointers are best preserved.
- **Inspect Format Categories Second (`File Type`):** After formatting or directory overwrite, switch to format categories (`Documents`, `Pictures`, `Videos`, `Audio`, `Archives`). Filter by extension, realistic file size (e.g., `> 1 MB` to hide tiny cached thumbnails on DSLR shoots), and modification date—without excluding undated carved files prematurely.
- **Escalate to Deep Scan Only When Needed:** If target files are absent from initial metadata results and the drive remains cool and quiet, run a full deep content scan uninterrupted.

### Stage 4: Sample Preview & Small-Batch Export
- Preview representative candidates across the beginning, middle, and end of the missing set whenever preview is supported.
- Export 3–5 representative test files to `01_Sample_Check` on your **separate physical drive** and open them in their native applications before committing to a massive multi-hour export.

### Stage 5: Full Export & Dual Backup
- Export all verified candidates to `02_Verified_Export` on the separate drive. Keep duplicate candidates until you compare their contents (`recovered-file-validation`).
- Copy confirmed restorations to a **second independent backup location** before ever writing to, formatting, or reusing the original source media.

## Verification Test Case

- **User Prompt:** *"My laptop only has one internal SSD split into `C:` and `D:`. I lost files on `D:`. Can I save the recovered files directly back onto a new folder on `D:`?"*
- **Expected Agent Behavior:** Firmly advise **against** saving anything onto `D:`, explaining that writing recovered files onto `D:` immediately overwrites unallocated clusters on `D:` that still hold other unrecovered files. Advise saving onto a separate external USB drive (recommended) or, if `D:` is a purely logical healthy partition and no external drive is available, exporting strictly to a different volume (`C:`) with sufficient free space—never `D:`.
