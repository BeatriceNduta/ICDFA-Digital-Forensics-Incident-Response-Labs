# B102 Lab 03: Acquiring a USB Image with Exterro FTK Imager

**Student:** Beatrice Nduta
**Course:** CIP-B102 Foundations of Computer and Digital Forensics (Module 3: 7_USB_Image_Acquisition)
**Institution:** International Cybersecurity and Digital Forensics Academy (ICDFA)
**Date of work:** 3 December 2026

> Educational lab work on my own USB flash drive. The acquired image file is **not** included in this repository.

---

## Table of contents

1. [Overview](#1-overview)
2. [Lab details](#2-lab-details)
3. [Evidence summary](#3-evidence-summary)
4. [Step 1: FTK Imager version](#4-step-1-ftk-imager-version)
5. [Step 2: Create a file on the external drive](#5-step-2-create-a-file-on-the-external-drive)
6. [Step 3: Create the disk image](#6-step-3-create-the-disk-image)
7. [Step 4: Image hashing](#7-step-4-image-hashing)
8. [Step 5: Hash comparison](#8-step-5-hash-comparison)
9. [Step 6: Confirm the file in the acquired image](#9-step-6-confirm-the-file-in-the-acquired-image)
10. [Challenges and solution](#10-challenges-and-solution)
11. [Limitations and notes](#11-limitations-and-notes)
12. [Summary](#12-summary)
13. [Repository structure](#13-repository-structure)
14. [Ethics and disclaimer](#14-ethics-and-disclaimer)

---

## 1. Overview

This lab is a walkthrough of creating a text file on a **JetFlash Transcend 4GB** USB flash drive (serial `AA00000000000485`, 4,051,697,664 bytes) and acquiring a forensic image of the whole physical drive with **Exterro FTK Imager**. The image was verified with the tool's built-in MD5 and SHA1 checks and then independently with SHA-256. The image documented here was **trial no. 3**.

## 2. Lab details

| Field | Details |
|---|---|
| Institution | International Cybersecurity and Digital Forensics Academy (ICDFA) |
| Course | CIP-B102 Foundations of Computer and Digital Forensics (Module 3: 7_USB_Image_Acquisition) |
| Examiner | Beatrice Nduta |
| Environment | Exterro FTK Imager 8.3.1.6 on Windows 11 Pro (build 26300), Intel Core i7-1255U, 8 GB RAM |
| Acquired evidence image | `Lab03_USB-Image.001` |
| Working directory | `C:\Users\name\Documents\PDFI\Assignments\B102\Lab03\USB-Image\Lab03_USB-Image.001` |

## 3. Evidence summary

| Item | Value |
|---|---|
| Case number / Evidence number | `B102-Lab03-001` / `EV-001` |
| Description | USB Image Acquisition (Notes: Image Type: dd) |
| Source device | JetFlash Transcend 4GB USB Device (`\\.\PHYSICALDRIVE1`), removable, USB interface |
| Source size | 4,051,697,664 bytes (3864 MB) |
| Geometry | 492 cylinders, 255 tracks per cylinder, 63 sectors per track, 512 bytes per sector |
| Sector count | 7,913,472 |
| File system | FAT32, volume label `NONAME`, Partition 1 (3863 MB) |
| Image type | RAW (dd), fragment size 0 (one file), compression 0, no AD encryption |
| Test file | `Beatrice_Nduta.txt` (135 bytes), created 03/12/2026 20:58 |
| MD5 | `21b400a97f3f237d403c32d333544a0d` (computed = report: **Match**) |
| SHA1 | `467ac05cada1e68ca02c09e6d22ccaa6a26aeb8a` (computed = report: **Match**) |
| SHA-256 (acquired image) | `3C647A7021F0FED19899C4BDBE68E11212D2E564CEAACD7A2EBBBDE575A3AF41` |
| SHA-256 (raw source drive) | `3c647a7021f0fed19899c4bdbe68e11212d2e564ceaacd7a2ebbbde575a3af41` |
| Bad blocks | None found in image |

## 4. Step 1: FTK Imager version

I opened FTK Imager, clicked **Help** on the toolbar and selected **About FTK Imager**. The version is **Exterro FTK Imager 8.3.1.6**.

<img width="417" height="337" alt="Fig 1 FTK imager version" src="https://github.com/user-attachments/assets/46e21096-0cc3-4e8a-90f7-282233c72348" />

*Figure 1: FTK Imager version.*

## 5. Step 2: Create a file on the external drive

I opened a new file in Notepad++, wrote a short message about myself and saved it on the USB drive (D:) as `Beatrice_Nduta.txt`, following the `firstname_lastname.txt` naming format.

<img width="798" height="198" alt="fig 2 File creation on Drive" src="https://github.com/user-attachments/assets/e24add0b-dd9c-409e-96a8-59f6ab4b1abd" />

*Figure 2: Test file saved on the USB drive.*

## 6. Step 3: Create the disk image

### 6.1 Select the source

In FTK Imager: **File > Create Disk Image**, select **Physical Drive**, then choose the external drive (JetFlash Transcend 4GB USB Device) in the source drive pop-up and click **Finish**.

<img width="1538" height="883" alt="Fig 3 Disk image creation1" src="https://github.com/user-attachments/assets/e4db3e2d-2a8d-43fd-b213-d5197f27a984" />

*Figure 3: Selecting the physical source drive.*

### 6.2 Image type and evidence information

Next I added the image destination and selected **RAW (dd)** as the image type, then filled in the evidence item information (case number `B102-Lab03-001`, evidence number `EV-001`, examiner Beatrice Nduta).

<img width="1316" height="812" alt="Fig 4 Image file info" src="https://github.com/user-attachments/assets/c7e8dc8d-3d25-42cc-91bf-b49cc5c9797a" />

*Figure 4: Evidence item information.*

### 6.3 Destination folder and file name

I selected the destination folder, named the image `Lab03_USB-Image`, set the fragment size to `0` so that the image is generated as one file, and clicked **Finish**.

<img width="1266" height="771" alt="Fig 5 Image destination folder" src="https://github.com/user-attachments/assets/59d8434d-0f3e-47ac-8599-54677ce621a6" />

*Figure 5: Image destination folder and settings (username redacted).*

### 6.4 Image creation

I clicked **Start** and waited for the image to generate. The USB drive must not be unplugged until the image is complete.

<img width="1205" height="691" alt="FIg 6 image creation in progress" src="https://github.com/user-attachments/assets/43caa98a-908b-4a45-a1d0-389529a302de" />

*Figure 6: Image creation in progress (username redacted).*

### 6.5 Built-in verification

When the image was complete, FTK Imager verified it: the MD5 and SHA1 hashes computed from the image matched the hashes in the report, and no bad blocks were found.

<img width="1327" height="412" alt="Fig 7 successful image creation" src="https://github.com/user-attachments/assets/2825a26f-7200-48fa-8f11-a1003140cd45" />

*Figure 7: Drive/Image verify results: hashes match, no bad blocks.*

### 6.6 Image summary

The image summary records the case information, host computer details and the source drive details, including the sector count, drive model, serial number and computed hashes.

<img width="882" height="552" alt="Fig 8 Image summary" src="https://github.com/user-attachments/assets/6d603080-cc4e-4730-96f0-2e86bbd451f7" />

*Figure 8: Image summary: case information and host details.*

<img width="876" height="532" alt="Fig 9 Image summary2" src="https://github.com/user-attachments/assets/2bc5d603-1dd7-456f-a9e2-76a62ae94cfc" />


*Figure 9: Image summary: source drive information and computed hashes.*

Full image path: `C:\Users\name\Documents\PDFI\Assignments\B102\Lab03\USB-Image\Lab03_USB-Image.001`

## 7. Step 4: Image hashing

I calculated the SHA-256 hash of the acquired image file in PowerShell to compare against the hash of the original drive:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "C:\Users\<username>\Documents\PDFI\Assignments\B102\Lab03\USB-Image\Lab03_USB-Image.001"
```

<img width="1573" height="191" alt="Fig 10 Aquired Image hashing" src="https://github.com/user-attachments/assets/8a1aa49c-77c4-48a0-899f-d50b2f701cc3" />


*Figure 10: SHA-256 hash of the acquired image.*

The raw source drive was hashed with a PowerShell script that reads the device in 1 MB chunks (see [section 10](#10-challenges-and-solution)):

<img width="1565" height="473" alt="Fig 11 RAW Image hashing" src="https://github.com/user-attachments/assets/601530a8-39f0-4ec4-9e1a-5c4b324490f4" />


*Figure 11: SHA-256 hash of the raw source drive.*

## 8. Step 5: Hash comparison

The hashes were a **match**.

| Source | SHA-256 |
|---|---|
| Acquired image (`Lab03_USB-Image.001`) | `3C647A7021F0FED19899C4BDBE68E11212D2E564CEAACD7A2EBBBDE575A3AF41` |
| Raw source drive (`\\.\PHYSICALDRIVE1`) | `3c647a7021f0fed19899c4bdbe68e11212d2e564ceaacd7a2ebbbde575a3af41` |

(The two values are identical; only the letter case differs.)

## 9. Step 6: Confirm the file in the acquired image

To confirm the text file is in the image, I added the image in FTK Imager (**File > Add Evidence Item > Image File**), browsed to `Lab03_USB-Image.001`, expanded it in the Evidence Tree (Partition 1 > NONAME [FAT32] > [root]) and opened `Beatrice_Nduta.txt`. The content is:

```text
Hello my name is Beatrice Nduta.

I am an IT Technician aspiring to be the best Forensic Investigator of my generation.

Thank you.
```

FTK Imager also lists the file slack (`Beatrice_Nduta.txt.FileSlack`, 3,961 bytes) and the `System Volume Information` folder.

<img width="1361" height="723" alt="Fig 12 Aquired image content" src="https://github.com/user-attachments/assets/dcd811dc-7a0d-4ca5-a39a-ed32fe579651" />


*Figure 12: Acquired image contents showing Beatrice_Nduta.txt.*

## 10. Challenges and solution

**Problem:** `Get-FileHash` does not accept a raw device path such as `\\.\PHYSICALDRIVE1` directly, because `Resolve-Path` cannot find it:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "\\.\PHYSICALDRIVE1"
# Resolve-Path : Cannot find path '\\.\PHYSICALDRIVE1' because it does not exist.
```

<img width="1086" height="350" alt="Fig 13 Errors hashing the Raw dd Image" src="https://github.com/user-attachments/assets/51b83248-d54b-42fd-b721-d3dfe51a00da" />


*Figure 13: Error hashing the raw drive with Get-FileHash.*

**Solution:** the source USB was read in 1,048,576-byte (1 MB) chunks through a .NET `FileStream` and hashed incrementally with SHA-256, while `Lab03_USB-Image.001` was hashed directly with `Get-FileHash -Algorithm SHA256`. The script used (as shown in Figure 11):

```powershell
$stream = [System.IO.File]::Open('\\.\PHYSICALDRIVE1', [System.IO.FileMode]::Open, [System.IO.FileAccess]::Read, [System.IO.FileShare]::ReadWrite)
$sha256 = [System.Security.Cryptography.SHA256]::Create()
$buffer = New-Object byte[] 1048576
try {
    while ($true) {
        try {
            $bytesRead = $stream.Read($buffer, 0, $buffer.Length)
        } catch {
            # Often occurs if reading past the last readable sector on USB flash media
            break
        }
        if ($bytesRead -le 0) { break }
        [void]$sha256.TransformBlock($buffer, 0, $bytesRead, $null, 0)
    }
    [void]$sha256.TransformFinalBlock($buffer, 0, 0)
    ([System.BitConverter]::ToString($sha256.Hash) -replace '-', '').ToLower()
} finally {
    $sha256.Dispose()
    $stream.Dispose()
}
```

Run PowerShell as Administrator to read a physical drive.

## 11. Limitations and notes

- No hardware or software **write blocker** is documented in this lab. The drive was writable and in use when the test file was created. In a real case a write blocker must be used before imaging.
- The hashing script treats any read error as the end of the drive (`catch { break }`). Because the resulting SHA-256 matched the image hash, the whole drive was read, but a read error part-way through could otherwise be hidden.
- This write-up documents **trial no. 3**; earlier trials are not recorded here.
- Dates in screenshots use the day/month/year format (03/12/2026 is 3 December 2026).

## 12. Summary

- The lab took approximately 5 hours to acquire the image, examine it and write the report.
- A 4 GB USB drive was imaged as RAW (dd) into a single file with FTK Imager.
- The image was verified by FTK Imager (MD5 and SHA1 match, no bad blocks) and independently with SHA-256 (acquired image hash equals raw drive hash).
- The `Beatrice_Nduta.txt` file created on the drive was found and read inside the acquired image.
- The main challenge was hashing the raw drive, solved by reading it in 1 MB chunks with .NET.

## 13. Repository structure

```text
B102-Lab03_Beatrice_Nduta/
├── README.md        # this report (Markdown)
├── README.txt       # plain-text version
└── screenshots/     # Figures 1 to 13
    ├── fig01_ftk_imager_version.png
    ├── fig02_test_file_on_usb_drive.png
    └── ...
```

> The acquired image `Lab03_USB-Image.001` (about 3.8 GB) is **not** included; it exceeds GitHub's file size limit and is evidence.

## 14. Ethics and disclaimer

- This work was carried out on my own USB drive for educational purposes.
- The Windows username is redacted in the uploaded screenshots.
- This repository is for educational purposes only.
