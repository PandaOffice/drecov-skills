---
name: recovered-file-validation
description: Guides rigorous post-recovery integrity auditing for restored photos, MP4/MOV videos, Excel spreadsheets, multi-page documents, and compressed archives before original source media is reused.
---

# Recovered File Integrity Validation (`recovered-file-validation`)

Use this skill after files have been exported to a separate destination drive—or when a user asks how to confirm whether recovered files are truly intact before formatting or reusing their source disk or SD card.

## Golden Validation Principles

1. **Thumbnails & Filenames Prove Nothing Alone:** A visible icon or thumbnail in File Explorer / Finder only proves that an embedded preview header or frame #1 decoded—not that the full file survived unfragmented.
2. **Never Format or Reuse the Source Media First:** Keep the original affected SD card, USB stick, or hard drive untouched until restored files pass native validation **and** are backed up in two separate locations.
3. **Run Repairs Strictly on Duplicate Copies:** If testing an application's repair utility (such as Excel *Open and Repair* or video repair), always operate on a **duplicate copy** of the exported file.

## Format-Specific Verification Checklists

### 1. Photos & Images (`JPG`, `PNG`, `TIFF`, `WEBP`, `BMP`, `GIF`)
- Check **pixel dimensions and byte size** (*Properties -> Details* on Windows or *Get Info* on macOS) to distinguish full-resolution originals (e.g., `6000 × 4000 px`, `8–15 MB`) from small cached thumbnails (`< 300 KB`).
- Open the image at `100%` (`1:1`) zoom and inspect the **bottom third of the frame**, where partial cluster overwrites or truncation typically appear as gray blocks, color shifts, or horizontal banding.

### 2. Videos & Audio (`MP4`, `MOV`, `AVI`, `MKV`, `MP3`, `WAV`, `M4A`)
- Distinguish full-bitrate camera recordings (`350 MB – 1.5 GB+` per minute of `4K`) from lightweight camera proxy files (`20–60 MB`).
- Open in **VLC Media Player** or **QuickTime Player** and verify expected total duration and resolution.
- **5-Point Timeline Scrub (`0%`, `25%`, `50%`, `75%`, `99%`):** Scrub across the entire recording—including the final 5 seconds—to check for frozen frames, macroblock corruption, early cutoffs, or audio/video desynchronization.

### 3. Spreadsheets (`XLSX`, `XLS`)
- Confirm the file is a full workbook (`15 KB+`) rather than a `165-byte` `~$` owner-lock stub.
- If Excel prompts to repair, run **File -> Open -> Browse -> Open dropdown -> Open and Repair...** on a **duplicate copy** (test *Repair* before *Extract Data*, as *Extract Data* can convert formulas into static values).
- Audit every worksheet tab (including hidden tabs), search for unexpected `#REF!`, `#NAME?`, or `#VALUE!` errors across all sheets, and reconcile summary totals against known control figures.

### 4. Word Documents & PDFs (`DOCX`, `DOC`, `PPTX`, `PDF`, `TXT`)
- Scroll all the way to the **final page or slide** to verify that tables, embedded graphics, and trailing text were not truncated mid-stream.

### 5. Compressed Archives (`ZIP`, `RAR`, `7Z`, `TAR`)
- Run a built-in archive integrity check (`7z t Copy_Archive.zip` or `7-Zip -> Test Archive`) to verify `CRC32` checksums of every internal member rather than merely viewing the outer file list.

## If Validation Fails on a File
- Do **not** give up after checking only one exported entry: guide the user to check alternative candidates in the scan results (such as earlier `.tmp` / `UnSaved Files` autosaves or un-named entries under `File Type` sorted by size and date).

## Verification Test Case

- **User Prompt:** *"My recovered wedding `.mp4` videos show thumbnails in Explorer and the right file sizes! Can I format my SD card for tomorrow's shoot now?"*
- **Expected Agent Behavior:** Tell the user **Wait — do NOT format the SD card yet!** Explain that an `.mp4` thumbnail only confirms the opening frame decoded, walk them through checking total duration plus scrubbing 5 points (`0%` to `99%`) with audio in VLC/QuickTime, and advise using a spare SD card tomorrow until every recovered clip is verified end-to-end and backed up onto two independent drives.
