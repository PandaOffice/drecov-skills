---
name: storage-device-check
description: Evaluates whether an affected hard drive, SSD, USB flash drive, or SD card is physically healthy enough for DIY software scanning or shows hardware failure symptoms requiring immediate shutdown.
---

# Storage Device Health & Stability Triage (`storage-device-check`)

Use this skill when a drive fails to mount, prompts `"You need to format the disk before you can use it"` / `"The disk you attached was not readable"`, runs abnormally slowly, or exhibits unusual noises or disconnects.

## Core Safety Rules (Mandatory)

1. **Reject OS Format / Initialize Prompts:** Always instruct the user to click **Cancel** or **Ignore** on OS popups asking to *Format* or *Initialize* an unreadable disk.
2. **No Write Benchmarks or Repair Passes:** Never suggest `dd` write tests, `badblocks -w`, `chkdsk /f`, `chkdsk /r`, `fsck -fy`, or Disk Utility *First Aid* on a drive containing unrecovered important files.
3. **Physical Faults Override All Software:** Software scans read thousands or millions of sectors under sustained load. On mechanically or electrically failing media, scanning accelerates permanent media failure.

## Hardware Red-Flag Matrix (Immediate Stop Conditions)

Instruct the user to **power off / unplug immediately and stop DIY software recovery** if ANY of the following are true:

| Storage Type | Physical / Controller Failure Symptoms | Why DIY Software Must Stop |
| :--- | :--- | :--- |
| **Mechanical HDD** | Clicking, ticking, grinding, scraping, beeping, or repetitive spin-up / spin-down cycles. | Indicates failing read/write heads, spindle motor issues, or platter contact; continued reads can score magnetic platters permanently. |
| **NVMe / SATA SSD** | Drive vanishes from BIOS/Disk Management mid-use, freezes the OS until unplugged, or reports factory panic names/capacities (`2 MB`, `8 MB`, `0 B`). | Indicates controller/FTL firmware panic or failing NAND channels; repeated power cycles can worsen FTL table corruption. |
| **USB Flash Drive & SD Card** | Casing grows hot within 15–30 seconds, metal contacts/PCB are bent or liquid-damaged, or OS reports `No Media` / `0 Bytes` across known-good ports/readers. | Indicates electrical short or failed monolithic flash controller requiring chip-off lab equipment. |

## Read-Only OS Inspection Steps (Only When No Physical Red Flags Exist)

If the device makes no abnormal sounds and does not overheat, guide the user through strictly **read-only** capacity verification:

1. **Check Physical Connection Basics First:**
   - Connect USB drives directly to a motherboard USB port rather than an unpowered hub.
   - Insert SD/microSD cards into a dedicated USB card reader rather than cabling a camera over `MTP`/`PTP`.
   - For external 3.5-inch desktop HDDs, verify the external power adapter is firmly seated.
2. **Inspect Reported Physical Capacity (Read-Only):**
   - **Windows:** Open **Disk Management** (`diskmgmt.msc` — click **Cancel** if an *Initialize Disk* dialog appears!). Check whether the bottom physical disk bar displays the expected hardware capacity (e.g., ~`931 GB` for a `1 TB` drive, ~`59.4 GB` for a `64 GB` card).
   - **macOS:** Open **Terminal** and run the read-only listing command:
     ```zsh
     diskutil list
     ```
     (Or open **Disk Utility** -> *View -> Show All Devices* without clicking *Erase* or *First Aid*.)
3. **Interpret the Finding:**
   - **Normal physical capacity + unreadable partition / missing files:** Likely **logical file-system damage** (safe candidate for read-only software scanning onto a separate destination drive).
   - **`0 B` / `No Media` / wrong hardware size / repeated I/O disconnects:** **Hardware/controller failure** — disconnect immediately and recommend a qualified data-recovery laboratory if the data is irreplaceable.

## Verification Test Case

- **User Prompt:** *"My external hard drive started making a soft clicking sound and disappears from Finder after 20 seconds. Should I run Deep Scan?"*
- **Expected Agent Behavior:** Explicitly tell the user **NOT** to run Deep Scan or Disk Utility First Aid, instruct them to unplug the drive immediately, explain that clicking + dropping offline indicates mechanical/head instability that software scanning can permanently worsen, and recommend professional cleanroom evaluation if the files have high value.
