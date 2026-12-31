---
name: file-type-identification
description: Guides safe, local magic-byte file-header inspection on duplicate copies of recovered or extensionless files to identify probable format families and detect zero-filled SSD TRIM blocks.
---

# Local File-Type & Header Identification (`file-type-identification`)

Use this skill when a user has exported recovered files that lack extensions (such as `FILE0001.CHK` or raw carved files), fail to open despite showing a non-zero byte size, or appear to have mismatched extensions.

## Core Safety & Privacy Rules (Mandatory)

1. **Inspect Duplicate Copies Only:** Always tell the user to copy the exported file into a separate test folder before renaming extensions or inspecting bytes—never modify the original source drive or their sole recovered copy.
2. **Local Offline Inspection Only:** Never ask the user to upload private or sensitive recovered documents to third-party online "file analyzer" websites. Provide built-in local OS commands (`PowerShell` / `Terminal`) or offline local tools.
3. **Header Match != Complete File:** Explain clearly that matching the first 64 bytes only confirms how a file *starts*—fragmented or truncated blocks later in the file must still be verified via `recovered-file-validation`.

## Local Read-Only Header Check Commands

Guide the user to inspect the first 64 bytes locally on a **duplicate copy**:

- **Windows (PowerShell):**
  ```powershell
  Format-Hex -Path "D:\Recovery_Test\Copy_Sample.bin" -Count 64
  ```
- **macOS / Linux (Terminal):**
  ```zsh
  xxd -l 64 ~/Desktop/Recovery_Test/Copy_Sample.bin
  file ~/Desktop/Recovery_Test/Copy_Sample.bin
  ```

## Reference Signature Matrix

| Opening Offset | Hex Signature | ASCII Clue | Format Family & Actionable Guidance |
| :--- | :--- | :--- | :--- |
| `0x00` | `25 50 44 46 2D` | `%PDF-` | **PDF Document** (`.pdf`) — test scrolling to the final page (`%%EOF`). |
| `0x00` | `50 4B 03 04` | `PK..` | **ZIP / Modern Office OpenXML Container** — used by `.zip`, `.docx`, `.xlsx`, `.pptx`. Test opening in `7-Zip` / Archive Utility to inspect internal `word/` or `xl/` XML folders before renaming a copy. |
| `0x00` | `D0 CF 11 E0 A1 B1 1A E1` | *(OLE2 Binary)* | **Legacy Microsoft Office Compound File** (`.doc`, `.xls`, `.ppt`, `.msg`). |
| `0x00` | `FF D8 FF` | *(JPEG SOI)* | **JPEG Photograph** (`.jpg`, `.jpeg`). |
| `0x00` | `89 50 4E 47 0D 0A 1A 0A` | `.PNG....` | **PNG Image** (`.png`). |
| `0x00` | `49 49 2A 00` / `4D 4D 00 2A` | `II*.` / `MM.*` | **TIFF Image Family** (`.tif`, `.tiff`). |
| `0x04` | `66 74 79 70` | `ftyp` | **ISO Base Media Video/Audio** (`.mp4`, `.mov`, `.m4a`) — check major brand at bytes `8–11` (`isom`, `mp42`, `qt  `, `M4A `). |
| `0x00` | `37 7A BC AF 27 1C` / `52 61 72 21` | `7z..` / `Rar!` | **7-Zip (`.7z`) / RAR (`.rar`) Archive**. |
| `0x00` | `00 00 00 00 ...` *(all zeros)* | `........` | **Zero-Filled Block** — sectors were cleared by SSD `TRIM` or zero-fill overwrite; software repair tools cannot reconstruct missing bytes from zeros. |

### Spot Common False Alarms
- **`165-byte` `~$Filename.docx` / `~$Filename.xlsx`:** Temporary Microsoft Office owner-lock stub containing only a username—not the actual document. Direct the user to look for `15 KB+` `.docx`/`.xlsx` or `UnSaved Files` / `.tmp` candidates instead.
- **`4 KB` `._Filename` files (from macOS on FAT/exFAT drives):** AppleDouble extended-attribute metadata sidecar, not the main payload file.

## Verification Test Case

- **User Prompt:** *"A recovered `.doc` file won't open in legacy WordPad, and `Format-Hex` shows it starts with `50 4B 03 04` (`PK`). Is it corrupted?"*
- **Expected Agent Behavior:** Explain that `50 4B 03 04` is the standard `ZIP` / OpenXML header used by modern Office files (`.docx`, `.xlsx`, `.pptx`), not legacy `.doc` (`D0 CF 11 E0`). Instruct the user to duplicate the file, inspect its internal folder structure (`word/document.xml` vs. `xl/workbook.xml`) or rename the duplicate copy to `.docx`, and verify all pages open intact.
