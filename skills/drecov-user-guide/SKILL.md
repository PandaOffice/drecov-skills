---
name: drecov-user-guide
description: Official product usage guide for PandaOffice Drecov Data Recovery on Windows (v2.1.5.0) and macOS 11.0+ (v1.0.0.1). Covers installation safety, macOS Full Disk Access, scan modes, two-tab filtering, file preview, separate-drive saving, supported languages, and free-trial vs. license boundaries.
---

# PandaOffice Drecov Product Usage Guide (`drecov-user-guide`)

Use this skill when a user asks how to download, install, configure permissions, scan, filter, preview, repair, or save recovered files using **PandaOffice Drecov Data Recovery** on Windows or macOS.

## Verified Product Facts & Compliance Boundaries (Strict)

Always adhere to these verified product specifications—never invent unsupported features or make absolute recovery guarantees:

- **Supported Operating Systems & Current Releases:**
  - **Windows:** Available for Windows (`v2.1.5.0`, `Drecov_for_Win.official.exe`, DigiCert Authenticode signed by `Panda Office Limited`).
  - **macOS:** Available for **macOS 11.0 or later** (`v1.0.0.1`, `Drecov_for_Mac.official.dmg`, Apple Notarized `Developer ID Application: Panda Office Limited`).
  - *Note:* Feature availability and compatibility may vary depending on operating system and device. Do not promise unverified CPU architectures, OS bitness matrices, or universal support for all file systems.
- **Supported Storage Devices:** Hard Disk Drives (HDDs), Solid-State Drives (SSDs), External Hard Drives, USB Flash Drives, SD Cards, and Disk Partitions (when readable and physically stable).
- **Representative Supported File Categories:**
  - **Documents:** `DOC`, `DOCX`, `XLS`, `XLSX`, `PPT`, `PPTX`, `PDF`, `TXT`
  - **Photos:** `JPG`, `JPEG`, `PNG`, `BMP`, `GIF`, `TIFF`, `WEBP`
  - **Videos:** `MP4`, `MOV`, `AVI`, `MKV`
  - **Audio:** `MP3`, `WAV`, `M4A`
  - **Archives:** `ZIP`, `RAR`, `7Z`, `TAR`
  - *(Additional file types may be supported depending on the recovery scenario; recovery, preview, and repair availability vary by format, file condition, storage device, and OS.)*
- **11 Built-In Software Interface Languages:** English, Español, Français, Deutsch, Italiano, Português, 日本語, Nederlands, Polski, 繁體中文 (Traditional Chinese), and العربية (Arabic).
- **Free Trial vs. Paid Entitlement Boundary:**
  - **Free Trial includes:** Selecting a storage device, scanning for lost/deleted files, browsing and searching scan results, filtering by `File Status`, `File Type`, `Date Modified`, and `File Size`, and previewing supported files when available.
  - **Paid entitlement required:** Saving recovered files requires a **valid recovery license or available recovery credits** (and saving repaired files under *Corrupted File Repair* requires corresponding entitlements). Never claim `"Unlimited Free Recovery"` or `"100% Recovery Success"`.

## Official Step-by-Step Workflow

### 1. Safe Installation & macOS Permissions
- **Cross-Drive Rule:** Download and install Drecov onto a drive **different** from the partition where files were lost.
- **macOS DMG Installer (`Drecov_for_Mac.official.dmg`):** Mount the `.dmg`, double-click **Drecov Installer**, and click **Install Now** while connected to the internet.
- **macOS Full Disk Access (Required for Protected `Macintosh HD` Locations):**
  1. Open **Apple menu -> System Settings -> Privacy & Security -> Full Disk Access** (or click **Setting Now** in Drecov's setup prompt).
  2. Enable the switch next to **Drecov** and authenticate with your Mac administrator password (*never enter your PandaOffice account password into a macOS system prompt*).
  3. Click **Quit & Reopen** so read access takes effect.
- **Password-Protected Volumes:** If an encrypted volume prompts for its password, enter the volume's password to unlock logical read access; Drecov never bypasses volume encryption.

### 2. Choose Target Location or Sidebar Mode
- **Lost Data Recovery:**
  - **Hard Drive Recovery** (Windows) / **Hard Drives and Locations** (macOS): Select internal/external partitions or **Quick Access** locations (`Desktop`, `Recycle Bin` / `Trash`, `Documents`, `Select Folder`).
  - **SD Card Recovery:** Dedicated mode for camera/drone/phone memory cards via card reader (use top-right **Refresh** if newly inserted).
- **Advanced Recovery:**
  - **Deep Scan Recovery:** Exhaustive content-based scan when formatted or older deleted files do not appear in the initial scan.
  - **Lost Partition Recovery** (Windows) / **Disk Image** (macOS).
- **Corrupted File Repair:** Dedicated **Video Repair**, **Photo Repair**, **Audio Repair**, and **Document Repair** tools in the left sidebar.
- **Scan Result Management:** Click the top-right **History** icon to reload saved scan sessions without rescanning from scratch.

### 3. Scan, Filter & Preview Results
1. After clicking **Scan**, wait for the **`"Scan Completed!"`** summary pop-up showing discovered file counts and total size, then click **`"Go to Recover"`**.
2. Toggle the left explorer between:
   - **`File Location`:** Original directory structure (`Recycle Bin` / `Trash`, `Users`, `DCIM`, `UnSaved Files`, `Reconstructed` / `File Path Lost`).
   - **`File Type`:** Format groups (`Pictures`, `Videos`, `Document`, `Audio`, `Archives`, `UnSaved Files`).
3. Narrow large lists using top-right **Filter** (`File Status`, `File Type`, `Date Modified`, `File Size`) and **Search**.
4. **Preview Before Saving:** Double-click supported files to inspect pages, slides, worksheets, full-frame images (`1:1` zoom & rotate), videos, or archive file lists when available. Remind users that the bottom `Files Found` count reports discovered items rather than guaranteeing every item survived untouched.

### 4. Save to a Separate Green-Shield Drive
1. Select the checkboxes beside verified files and click **`"Recover"`**.
2. In **`"Select the path to save the data"`**, always choose a **separate physical storage device** (marked with a **green shield icon**)—never save back onto the source volume being recovered.
3. Keep **`"Eliminate damaged files"`** and **`"Restore file path"`** checked as needed, complete export, and open saved files in their native applications to verify integrity.

## Official Resources & Private Support Routing

- **Official Releases & SHA-256 Checksums:** `https://github.com/PandaOffice/drecov-releases`
- **Official Product Site:** `https://drecov.pandaoffice.com/`
- **User Guide Hub:** `https://drecov.pandaoffice.com/user-guide.html`
- **Windows Tutorial:** `https://drecov.pandaoffice.com/how-to-use-pandaoffice-drecov-recover.html`
- **macOS Complete Manual:** `https://drecov.pandaoffice.com/complete-instructions-for-pandaoffice-drecov-mac/`
- **Plans & Licensing:** `https://store.pandaoffice.com/plans/recovery`
- **Private Order / Account / Technical Support:** `https://support.pandaoffice.com/support/contact` or `support@pandaoffice.com` *(instruct users never to post order numbers, emails, or personal files in public GitHub Issues)*.

## Verification Test Case

- **User Prompt:** *"I installed Drecov on my Mac (`macOS 14`), scanned my SD card, and found my photos. Can I save them for free directly back onto the SD card?"*
- **Expected Agent Behavior:** Answer both parts clearly and accurately: (1) During the free trial you can scan, filter, and preview supported photos to verify quality first, while saving recovered files requires a valid recovery license or available recovery credits; (2) **Never** save recovered photos directly back onto the same SD card, as doing so can overwrite other recoverable data—choose a separate destination folder on `Macintosh HD` or another external drive (marked with the green shield icon in `"Select the path to save the data"`), and verify the saved photos before reusing the SD card.
