<img width="3816" height="1911" alt="Fig 12 removing new lines" src="https://github.com/user-attachments/assets/b5fb70da-06a2-4a08-8053-f1dfbfca1911" /># CIP-B102 Lab 05: Data Carving and Deleted File Recovery

**Student:** Beatrice Nduta  
**Course:** CIP-B102 Foundations of Computer and Digital Forensics (ICDFA)  
**Date of work:** 8 to 9 December 2026

> Educational lab work on authorised training files. The evidence files (`J_ub_law.jpg`, `File_carving.docx`, `120M.7z` and the 119 MiB image `usb_fat_carving.001`) come from the course repository and are not included here.

## Contents

- [1. Overview](#1-overview)
- [2. Tasks 1 and 2: JPEG Structure, Hexadecimal Conversion and Reconstruction](#2-tasks-1-and-2-jpeg-structure-hexadecimal-conversion-and-reconstruction)
- [3. Task 3: Manual and Automated Carving from a Compound Document](#3-task-3-manual-and-automated-carving-from-a-compound-document)
- [4. Tasks 4 and 5: Disk Image Verification and FAT16 Examination](#4-tasks-4-and-5-disk-image-verification-and-fat16-examination)
- [5. Task 6: Automated Carving with Scalpel](#5-task-6-automated-carving-with-scalpel)
- [6. Limitations](#6-limitations)
- [7. Findings and Conclusion](#7-findings-and-conclusion)
- [Repository structure](#repository-structure)

---

| Field | Details |
|---|---|
| Institution | International Cybersecurity and Digital Forensics Academy (ICDFA) |
| Course | CIP-B102 Foundations of Computer and Digital Forensics, Lab 05: Data Carving and Deleted File Recovery |
| Examiner | Beatrice Nduta |
| Environment | Kali Linux VM, user kali; system clock in EAT (UTC+3) |
| Evidence files | J_ub_law.jpg, File_carving.docx, 120M.7z (containing usb_fat_carving.001) |
| Working directory | ~/CIP-B102_Lab05_Beatrice_Nduta/carvinglab (also evidence, reports, logs, Screenshots) |
| Date of work | 8 to 9 December 2026 |


## 1. Overview

Data carving is a digital forensics technique that extracts and reconstructs files or data fragments directly from raw storage data, such as unallocated space, slack space or corrupted drives, without relying on file system metadata. This lab examines the binary structure of a JPEG file, reconstructs it from hexadecimal, carves an embedded image out of a Word document by hand, then recovers deleted files from a FAT16 USB image using The Sleuth Kit and Scalpel. All carving was done on working copies, and each result was checked by hash comparison.


### Tools used

| Purpose | Tools |
|---|---|
| Acquisition and viewing | wget, ls, display (ImageMagick), exiftool 13.55 |
| Hex examination and reconstruction | file, xxd (including xxd -p and xxd -p -r), grep, tr, head, tail |
| File system structure | debugfs, fdisk, fls (The Sleuth Kit) |
| Manual and embedded-file carving | binwalk, dd |
| Archive and hash verification | 7z (7-Zip 26.01), hashdeep 1.0, md5sum, sha256sum, stat |
| Automated signature carving | scalpel 1.60 with /etc/scalpel/scalpel.conf |


### Evidence integrity record

| Artifact | Size (bytes) | MD5 | SHA-1 / SHA-256 |
|---|---|---|---|
| J_ub_law.jpg (source) | 1,692,150 | 83a360ac7f7e0ca318e5bfe39f95f137 | SHA-256 238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468 |
| reconstructed.jpg | 1,692,150 | 83a360ac7f7e0ca318e5bfe39f95f137 | SHA-256 238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468 (identical) |
| File_carving.docx | 97,702 | 9b1439ffd4a30d86a08299e659210590 | Not recorded |
| cat_again.jpg and image1.jpeg | 85,046 | 597cef9fa6bab3b73312e8e274364b04 | SHA-256 eee248644fe8235ea159514fbe1518af8cb269cf1f76ddba1dfb3a6d94092f24 (identical) |
| 120M.7z | 36,720,470 | dfe7b5424e54cd1bf50d5df47aceeb3c | SHA-1 2810745018afaa2da31dc17a8eb590fca66eeef7 |
| usb_fat_carving.001 | 124,780,544 | ba4a1d0ba49f4a6667b00a3b3e85e604 | SHA-1 bcc2d49fd49c9521ecb1739f6542c6bf327375ef (verified against reference file) |


## 2. Tasks 1 and 2: JPEG Structure, Hexadecimal Conversion and Reconstruction


### Step 1a: Working directory

**What this step means:** Every case gets its own folder so evidence, outputs, reports and logs stay separate. This prevents accidental overwriting, keeps paths predictable and makes the work repeatable, which is basic evidence-handling practice.

```bash
mkdir -p CIP-B102_Lab05_Beatrice_Nduta/{carvinglab,evidence,reports,logs,Screenshots}
cd CIP-B102_Lab05_Beatrice_Nduta/carvinglab
```

<img width="1767" height="472" alt="Fig 1 working dir" src="https://github.com/user-attachments/assets/d550046b-9d57-45cf-9ada-0bc883486630" />

*Figure 1: Case folder structure created.*

**What this shows:** mkdir -p with brace expansion created the case folder and its five sub-folders in one step. The first cd attempts failed (“no such file or directory”) because the name was typed with hyphens instead of underscores; after correcting it, cd worked. A separate working folder keeps files isolated, prevents accidental overwrites and keeps paths predictable.


### Step 1b: Acquire the image

**What this step means:** This step obtains the file to be examined. Work is done on this copy and the source is never changed, and its hash (recorded later) proves the copy stays unaltered.

```bash
wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_file/J_ub_law.jpg
ls -l J_ub_law.jpg
display J_ub_law.jpg
```

<img width="1267" height="320" alt="Fig 2 Aquiring the image" src="https://github.com/user-attachments/assets/573c97de-5b6a-419d-ac97-b7c14d32ef7c" />

*Figure 2: Sample JPEG downloaded.*

**What this shows:** wget -q downloaded J_ub_law.jpg into carvinglab and ls confirms it is present.

<img width="1342" height="572" alt="Fig 3 Aquired Image display" src="https://github.com/user-attachments/assets/8941a30a-7420-42af-999f-24953da2bd31" />

*Figure 3: Sample JPEG opened with display.*

**What this shows:** display (ImageMagick) opens the picture, which shows the University of Baltimore School of Law building. This visually confirms the download is a real image.


### Step 1c: Data units (blocks) of the image with debugfs

**What this step means:** A file’s content lives in numbered data blocks on the disk. Knowing which blocks hold the file, and that they are in one unbroken run, shows the file can be recovered by reading those bytes directly, which is the idea behind carving.

debugfs lists the data blocks allocated to a file on an ext file system. It was opened on the file system holding the file (sudo debugfs /dev/sda1) and the inode of J_ub_law.jpg was displayed.

<img width="745" height="267" alt="Fig 4 data units (blocks) using debugfs" src="https://github.com/user-attachments/assets/c7520618-7f8a-46ed-b02f-0bad4b7ff1d4" />

*Figure 4: Inode and data blocks of J_ub_law.jpg.*

**What this shows:** Inode 793719, regular file, mode 0664, size 1,692,150 bytes, one link. Blockcount 3312 is counted in 512-byte units: 3,312 × 512 = 1,695,744 bytes, which is 414 blocks of 4,096 bytes. This matches the single extent (0-413): 7378034-7378447, so the file is stored in one contiguous run of 414 blocks. A contiguous file is easy to carve. The times (all 8 Dec 2026, 21:07 to 21:12) are the download and viewing times.


### Step 1d: Identify the file type

**What this step means:** The file command decides the type from the file’s content (its magic bytes), not from the name, so a renamed or spoofed file cannot fool it.

```bash
file J_ub_law.jpg
```

<img width="1345" height="232" alt="Fig 5 Image file type" src="https://github.com/user-attachments/assets/f5ca6216-9ea3-466d-bee0-e5dad69e1fa4" />

*Figure 5: file command identifies a JPEG.*

**What this shows:** file reports JPEG image data, Exif standard, with the camera details (NIKON CORPORATION, NIKON D4), baseline encoding, 1920×1080 and 3 components. The Exif block records the original camera frame size (4928×3280), while the JPEG itself is 1920×1080.


### Step 1e: JPEG header and footer signatures

**What this step means:** A JPEG begins with FF D8 and ends with FF D9. These two markers are what a carving tool searches for to find where a picture starts and stops in raw data.

```bash
xxd J_ub_law.jpg | head
xxd J_ub_law.jpg | tail -n 2
```

<img width="647" height="336" alt="Fig 6 jpeg header and footer" src="https://github.com/user-attachments/assets/8a24a156-cc93-473a-93a7-455ab2b2a791" />

*Figure 6: JPEG header and footer in hexadecimal.*

**What this shows:** The file starts with ffd8 (Start Of Image) followed by ffe1 (the Exif APP1 marker), a length field and the text “Exif” and “II*” (little-endian TIFF header). The last line, at offset 0x19d1f0, ends with ffd9 (End Of Image). The ffd9 sits in the last two bytes, so the file ends at 0x19d1f6 = 1,692,150 bytes.


### Step 1f: First 120 bytes

**What this step means:** Looking at the first bytes shows the header layout: the start marker, the Exif block and where the camera metadata begins.

```bash
xxd -l 120 J_ub_law.jpg
```

<img width="625" height="232" alt="Fig 7 line exermination" src="https://github.com/user-attachments/assets/7420f31e-ae00-4062-9dca-7e3f4db32328" />

*Figure 7: First 120 bytes of the file.*

**What this shows:** xxd -l 120 limits the dump to the first 120 bytes (0x78). It shows the ffd8 ffe1 signature, the Exif and TIFF header, and the start of the first directory entries that hold the camera metadata.


### Step 1g: Hexadecimal data from specified byte offsets

**What this step means:** Jumping to a known offset lets an examiner read an exact location, such as the footer, and searching the plain hex shows how signatures can be located automatically.

```bash
xxd -s 0x19d1f0 J_ub_law.jpg
xxd -p J_ub_law.jpg | grep -i "ffd8ffe1"
xxd -p J_ub_law.jpg | head -5
```

<img width="577" height="310" alt="Fig 8 Examine hexadecimal data from specified byte offsets" src="https://github.com/user-attachments/assets/4537f025-4685-47e5-a36a-b33793b4456d" />

*Figure 8: Reading hex from a specific offset and searching plain hex.*

**What this shows:** xxd -s 0x19d1f0 starts the dump at the footer offset and shows ffd9 at the end. xxd -p prints plain hex without offsets, and grep -i finds the header string ffd8ffe1 at the very start of the output.


### Step 1h: Embedded metadata

**What this step means:** Exif metadata records the camera, software and dates stored inside the file. It helps establish where an image came from, but it can be edited, so it supports rather than proves a finding.

```bash
exiftool J_ub_law.jpg
```

<img width="1316" height="597" alt="Fig 9 relevant metadata" src="https://github.com/user-attachments/assets/3ea93137-2428-419f-a74d-eb5929bc8013" />

*Figure 9: Embedded metadata read with exiftool.*

**What this shows:** exiftool shows the Make (NIKON CORPORATION), model (NIKON D4), software (Adobe Photoshop 21.1 Macintosh), Modify Date 2020:08:20 10:20:05, copyright HOWARD KORN, keywords and exposure data. These internal dates differ from the file system times (8 Dec 2026), which only reflect the download.


### Step 1i: Forensic significance of signatures and metadata

- File signatures (magic bytes): operating systems and file browsers often trust extensions (.jpg, .pdf, .docx), which can be renamed, stripped or spoofed. Checking the header (FF D8) and footer (FF D9) confirms the true file type, detects extension mismatches and shows whether a file is complete or truncated. It also makes carving possible from unallocated space or raw disk images when file system metadata is gone.
- Embedded metadata: Exif and application segments can show when a photo was captured, which device or software created or edited it, and sometimes where it was taken. They also help check whether a carved image is intact or altered. Metadata can be stripped or forged, so it must be corroborated with other evidence.


### Step 2a to 2d: Plain hexadecimal representation

**What this step means:** Converting the binary file to hexadecimal text makes every byte visible and searchable. Removing line breaks stops a signature from being split across two lines, and saving the text keeps a portable copy of the file’s bytes.

```bash
xxd -p J_ub_law.jpg
xxd -p J_ub_law.jpg | grep -i -E "ffd8|ffd9"
xxd -p J_ub_law.jpg | tr -d '\n'
xxd -p J_ub_law.jpg > sample_hex.txt
```

<img width="1057" height="507" alt="Fig 10 plain Hex representation" src="https://github.com/user-attachments/assets/aedf0b93-cc1f-4f8c-8d1e-4d19be30a93e" />

*Figure 10: Plain hexadecimal output.*

**What this shows:** xxd -p prints only the hex bytes, 30 bytes per line, with no offsets or text column.

<img width="905" height="430" alt="Fig 11 relevant hex output search" src="https://github.com/user-attachments/assets/86639bc0-b246-440e-8124-4d7ccc6bec35" />

*Figure 11: Searching for signatures in the hex output.*

**What this shows:** grep -E "ffd8|ffd9" highlights every ffd8 and ffd9 in the hex. Besides the header and footer, these byte pairs also appear many times inside the data (for example in an embedded thumbnail or by chance). A signature match alone is therefore not proof of a file boundary; the position and the matching footer matter. Because xxd -p breaks lines, a signature split across two lines would also be missed.

<img width="3816" height="1911" alt="Fig 12 removing new lines" src="https://github.com/user-attachments/assets/55f6de93-f466-403f-90d2-167fc405777e" />

*Figure 12: Newlines removed from the hex output.*

**What this shows:** tr -d '\n' deletes the line breaks, giving one continuous hex string so a signature cannot be split across lines.

<img width="2487" height="1015" alt="Fig 13 hex rep txt file" src="https://github.com/user-attachments/assets/cd1548bd-3265-4933-ae79-c7a9f0f11923" />

*Figure 13: Hex representation saved to a text file.*

**What this shows:** xxd -p J_ub_law.jpg > sample_hex.txt saved the hex to sample_hex.txt, and cat displays it. The file keeps its line breaks, which xxd -r -p ignores when reversing.


### Step 2e to 2g: Reconstruct and verify

**What this step means:** Turning the hex text back into binary and then comparing sizes and hashes proves the conversion lost nothing. The same check is used to prove that any forensic copy is identical to its source.

```bash
xxd -p -r sample_hex.txt > reconstructed.jpg
display reconstructed.jpg
file reconstructed.jpg
ls -lh J_ub_law.jpg reconstructed.jpg
stat -c "%n: %s bytes" J_ub_law.jpg reconstructed.jpg
sha256sum J_ub_law.jpg reconstructed.jpg
md5sum J_ub_law.jpg reconstructed.jpg
```

<img width="1477" height="942" alt="Fig 14 image reconstruction using xxd" src="https://github.com/user-attachments/assets/be8c3b29-4de7-4e2a-93fd-f6be424fff50" />

*Figure 14: Image reconstructed from hexadecimal.*

**What this shows:** xxd -p -r converts the hex text back to binary. display opens reconstructed.jpg and shows the complete University of Baltimore School of Law image.

<img width="2427" height="560" alt="Fig 15 reconstructed image view" src="https://github.com/user-attachments/assets/95572796-13cc-4d38-84bd-8301cd30be43" />

*Figure 15: Header and footer of the reconstructed file.*

**What this shows:** file identifies reconstructed.jpg as the same Exif JPEG, and a dump of its first and last bytes shows the ffd8 ffe1 header and the ffd9 ending.

<img width="747" height="332" alt="Fig 16 Image hashes" src="https://github.com/user-attachments/assets/81dda37b-d221-4b47-9b63-100123e0d729" />

*Figure 16: Original and reconstructed file compared.*

**What this shows:** Both files are 1,692,150 bytes and have identical SHA-256 (238ff343…a91468) and MD5 (83a360ac…f95f137) hashes, proving an exact bit-for-bit reconstruction. Their modified times differ (8 Dec 21:08 and 9 Dec 12:42), which shows that identical content can carry different timestamps.


### Summary of Tasks 1 and 2

- Source and reconstructed files: J_ub_law.jpg and reconstructed.jpg in ~/CIP-B102_Lab05_Beatrice_Nduta/carvinglab.
- Conversion and reconstruction: J_ub_law.jpg was converted to plain hex (xxd -p), saved to sample_hex.txt and rebuilt with xxd -p -r sample_hex.txt > reconstructed.jpg.
- Visual and structural check: reconstructed.jpg displays completely, and file and xxd confirm the Exif header (ffd8ffe1) and footer (ffd9).
- Integrity: both files are 1,692,150 bytes (1.7M) with matching MD5 and SHA-256 hashes.


## 3. Task 3: Manual and Automated Carving from a Compound Document


### Step 3a: Examine the file structure with binwalk

**What this step means:** A .docx is really a ZIP package of smaller files. binwalk scans it for known signatures and reports each embedded file with its offset, which is how files hidden inside a container are found.

```bash
wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/File_Carving_Manually/File_carving.docx
ls -lh File_carving.docx
md5sum File_carving.docx
binwalk File_carving.docx
```

<img width="1712" height="1072" alt="Fig 17 Examining file structure using binwalk" src="https://github.com/user-attachments/assets/13ee3574-d9c4-4b03-9252-f3c79b607803" />

*Figure 17: Structure of File_carving.docx with binwalk.*

**What this shows:** A .docx file is a ZIP container. binwalk lists its entries with decimal and hexadecimal offsets. The earlier errors (“Cannot open file”) were caused by mistyped file names (a space instead of an underscore); once the exact name File_carving.docx was used, binwalk worked. The highlighted entry is word/media/image1.jpeg at offset 3882 (0xF2A), compressed and uncompressed size 85,046 bytes. The archive ends at offset 97,680 with a 22-byte footer (97,702 bytes in total).


### Step 3b: Embedded image data

**What this step means:** This identifies the target of the carve: the embedded picture, where it sits in the container, and its checksum for later comparison.

<img width="972" height="182" alt="Fig 18 embedded image data" src="https://github.com/user-attachments/assets/8415ccf6-4967-4567-92db-e7fcd6eb5b39" />

*Figure 18: Embedded image extracted by binwalk.*

**What this shows:** The binwalk output header for the extracted word/media/image1.jpeg shows its MD5 checksum, 597cef9fa6bab3b73312e8e274364b04, which is used later to compare with the manually carved image.


### Step 3c: Starting offset and length, then manual carving with dd

**What this step means:** To cut a file out of a container by hand, you need its exact start byte and length. dd then copies exactly those bytes into a new file, which is manual carving.

The ZIP entry starts at offset 3882. A ZIP local file header is 30 bytes plus the file name (word/media/image1.jpeg is 22 characters), so 52 bytes, and the JPEG data starts at 3882 + 52 = 3934. The next entry starts at 88,980, and 88,980 − 3,934 = 85,046 bytes. When the footer is used instead: Length = (footer offset − start offset) + 2.

```bash
dd if=File_carving.docx skip=3934 of=cat_again.jpg count=85046 bs=1
xxd cat_again.jpg | head -2
xxd cat_again.jpg | tail -2
```

<img width="1417" height="835" alt="Fig 19 starting byte offset and extraction length" src="https://github.com/user-attachments/assets/86924d8b-8850-4528-ad5e-e4a1ea5295dd" />

*Figure 19: Manual carve with dd.*

**What this shows:** dd copied 85,046 bytes starting at byte 3934 (bs=1 makes skip and count byte-exact). The carved file starts with ffd8 ffe0 … JFIF and ends with ffd9; the footer sits at 0x14c34, so (0x14c34 + 2) = 0x14c36 = 85,046 bytes, matching the length.


### Step 3d and 3e: Inspect and compare with binwalk -e

**What this step means:** Opening the carved picture shows it is valid, and comparing it with the file binwalk extracts automatically checks the manual method against an independent one. Identical hashes mean the carve is exact.

```bash
display cat_again.jpg
binwalk -e File_carving.docx
ls -lh cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg
sha256sum cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg
md5sum cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg
```

<img width="2177" height="716" alt="Fig 20 Curved image visualization" src="https://github.com/user-attachments/assets/d7659cbf-41d8-4c90-a6ce-bc533fb38e17" />

*Figure 20: Carved image displayed.*

**What this shows:** display opens cat_again.jpg and shows a complete, undistorted kitten photograph, so the manual carve is a valid image.

<img width="688" height="320" alt="Fig 21 binwalk -e extraction for image comparison" src="https://github.com/user-attachments/assets/5c63d890-50e6-44b3-bfe8-8dcf62fcd132" />

*Figure 21: Manual carve compared with binwalk -e.*

**What this shows:** binwalk -e extracted word/media/image1.jpeg automatically (with a non-fatal warning about other entries it could not extract). Both files are 85,046 bytes with identical SHA-256 (eee24864…94092f24) and MD5 (597cef9f…364b04). The extracted file keeps the ZIP’s stored date (1 Jan 1980), while cat_again.jpg has today’s date, again showing identical content with different timestamps.


### Summary of Task 3

- Archive analysis: binwalk found word/media/image1.jpeg inside the .docx ZIP container at offset 3882 (0xF2A), size 85,046 bytes; the data starts at 3934 after the 52-byte local header.
- Manual carving: dd extracted 85,046 bytes into cat_again.jpg (skip=3934, count=85046, bs=1), with valid ffd8 and ffd9 signatures.
- Automated extraction: binwalk -e extracted the same image despite a non-fatal warning.
- Verification: both files are identical in size, SHA-256 and MD5, confirming bit-level equivalence.


## 4. Tasks 4 and 5: Disk Image Verification and FAT16 Examination


### Step 4a: Acquire the USB image archive and hash it

**What this step means:** Hashing the downloaded archive before opening it records its fingerprint, so any later corruption or change can be detected.

```bash
wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_image/120M.7z
ls -lh 120M.7z
hashdeep -c md5,sha1 120M.7z
```

<img width="679" height="199" alt="Fig 22 New image aquiring and hashing" src="https://github.com/user-attachments/assets/8cc912ed-110e-4ac0-bcf0-e36de7cc6832" />

*Figure 22: USB image archive downloaded and hashed.*

**What this shows:** 120M.7z is 36 MB (36,720,470 bytes). hashdeep records MD5 dfe7b5424e54cd1bf50d5df47aceeb3c and SHA-1 2810745018afaa2da31dc17a8eb590fca66eeef7 before the archive is extracted.


### Step 4b: Extract the archive

**What this step means:** The archive contains the raw disk image and a text file of reference checksums. Extracting them makes the image ready for analysis.

```bash
7z l 120M.7z
7z e 120M.7z
```

<img width="671" height="511" alt="Fig 23 file extraction and verification" src="https://github.com/user-attachments/assets/61a83e28-31ea-411c-8174-b8b3697ebf56" />

*Figure 23: Archive listed and extracted with 7z.*

**What this shows:** 7z l lists two files: 120M/usb_fat_carving.001 (124,780,544 bytes, compressed to 36,720,256) and 120M/usb_fat_carving.001.txt (1,685 bytes, the reference checksums). 7z e extracts without folder paths, so it asked whether to replace an existing usb_fat_carving.001; answering A replaced it, and 7z reported “Everything is Ok” (2 files).


### Step 4c: Verify usb_fat_carving.001

**What this step means:** Comparing the image’s calculated hashes with the reference checksums confirms it is complete and unaltered before any analysis starts.

```bash
hashdeep -c md5,sha1 usb_fat_carving.001
grep "checksum" usb_fat_carving.001.txt
fdisk -l usb_fat_carving.001
```

<img width="666" height="224" alt="Fig 24 Verifying usb_fat_carving 001" src="https://github.com/user-attachments/assets/4ab24693-ca45-44e3-aa64-812fde741e6b" />

*Figure 24: Disk image verified against the reference checksums.*

**What this shows:** hashdeep computed MD5 ba4a1d0ba49f4a6667b00a3b3e85e604 and SHA-1 bcc2d49fd49c9521ecb1739f6542c6bf327375ef. Both are marked “verified” against the checksums in the reference file usb_fat_carving.001.txt, so the image is intact. fdisk then lists the partition table.


### Step 5a: Partition layout and file system entries

**What this step means:** The partition table says where the file system begins (sector 128). Forensic tools need this offset to read the file system correctly and list its files.

```bash
fdisk -l usb_fat_carving.001
fls -o 128 usb_fat_carving.001
```

<img width="826" height="556" alt="Fig 25 partition layout and deleted entries inspection" src="https://github.com/user-attachments/assets/62f2709f-6b7d-4bf8-a52e-f0e39e2382ab" />

*Figure 25: Partition layout and file listing.*

**What this shows:** fdisk shows a dos disklabel (identifier 0xa1159a00), 124,780,544 bytes (119 MiB, 243,712 sectors of 512 bytes) and one bootable partition usb_fat_carving.001p1 from sector 128 to 243,711 (243,584 sectors, 118.9M), type Id e (W95 FAT16 LBA). fls -o 128 reads the file system at that sector offset and lists its entries; deleted entries are marked with an asterisk.


### Step 5b: Separate allocated and deleted entries

**What this step means:** Allocated entries are normal files. Deleted entries (marked with an asterisk) still have their names in the directory, and they are the candidates for recovery.

```bash
fls -o 128 usb_fat_carving.001 | grep -v '\*'
fls -o 128 usb_fat_carving.001 | grep '\*'
```

<img width="433" height="377" alt="Fig 26 Examine file system entries and separate allocated - deleted  entries" src="https://github.com/user-attachments/assets/a4af602c-2222-40d0-9b79-97f178013ed0" />

*Figure 26: Allocated and deleted entries separated.*

**What this shows:** grep -v shows the allocated entries: volume label USB, System Volume Information, .dropbox.device, readme.docx and readme.txt, plus Sleuth Kit virtual entries ($MBR, $FAT1, $FAT2, $OrphanFiles). grep shows 29 deleted (*) entries: the directory old_File_Carving_files plus 28 files, including .bmp, .java, .doc, .gif, .html, .jpg (J_ub_law.jpg, J_ub_night.jpg), .pst, .png, .pdf, .pptx, .rtf, .tiff, .wav and .zip files.


### Summary of Tasks 4 and 5

- Disk layout: DOS disklabel 0xa1159a00, 124,780,544 bytes (119 MiB), 243,712 sectors; partition 1 starts at sector 128 and ends at 243,711 (243,584 sectors, 118.9M).
- File system: W95 FAT16 (LBA), Id e, marked bootable.
- Allocated entries: USB (volume label), System Volume Information, .dropbox.device, readme.docx, readme.txt and the virtual entries $MBR, $FAT1, $FAT2 and $OrphanFiles.
- Deleted entries: 29 in total (28 files and the directory old_File_Carving_files), with their original names still readable in the directory entries.


### Metadata-based recovery versus signature-based carving

|  | Metadata-based recovery | Signature-based carving |
|---|---|---|
| How it works | Uses file system structures (directory entries, FAT chains, inodes) found with tools such as fls and istat | Ignores the file system and scans raw bytes for header (magic number) and footer markers or format rules, using tools such as dd and scalpel |
| Strengths | Keeps original file names, sizes, timestamps and folder paths when the metadata is intact | Works when directory entries or the file system are corrupted, wiped or unallocated |
| Weaknesses | Fails or becomes unreliable if the metadata is damaged, wiped or reused | Loses original names and timestamps and struggles with fragmented files |


## 5. Task 6: Automated Carving with Scalpel


### Step 6a: Enable the JPEG rules

**What this step means:** Scalpel only carves the file types switched on in its configuration. Enabling the JPEG rules tells it which header and footer patterns to look for and the largest size to carve.

```bash
grep -n -C 2 "jpg" /etc/scalpel/scalpel.conf
sudo sed -i '/^#[[:space:]]*jpg[[:space:]]/s/^#[[:space:]]*//' /etc/scalpel/scalpel.conf
grep -n "jpg" /etc/scalpel/scalpel.conf
```

<img width="1181" height="522" alt="Fig 27 Examine Scalpel Configuration and Enable JPEG Rules" src="https://github.com/user-attachments/assets/466ddd54-ef7c-4063-afc5-4a9574a8b1ee" />

*Figure 27: Scalpel configuration and JPEG rules.*

**What this shows:** Lines 87 and 88 of /etc/scalpel/scalpel.conf were commented out. sed removed the leading # from the jpg lines. The active rules are: jpg y 5242880 \xff\xd8\xff???Exif footer \xff\xd9 REVERSE, and the same with JFIF. y means case-sensitive, 5,242,880 bytes (5 MiB) is the maximum size, ??? is a three-byte wildcard, and REVERSE tells Scalpel to search for the footer backwards from the maximum size.


### Step 6b: Carve usb_fat_carving.001

**What this step means:** Scalpel scans the whole raw image for those patterns and writes every match to an output folder. It works without the file system, so it can recover files whose directory entries are gone.

```bash
scalpel -c /etc/scalpel/scalpel.conf -o scalpel_usb usb_fat_carving.001
ls -la scalpel_usb
```

<img width="1347" height="461" alt="Fig 28 Output Directory and Carve usb_fat_carving 001" src="https://github.com/user-attachments/assets/7bd9a479-a71b-4a72-92ef-d4f1beeb50d6" />

*Figure 28: Scalpel run.*

**What this shows:** Scalpel 1.60 made two passes over the 119 MB image. The Exif rule found 8 files and the JFIF rule found 9 files. The run finished in 1 second with 17 files carved. The output folder holds audit.txt, jpg-0-0 and jpg-1-0.


### Step 6c and 6d: Count the carved files and read the audit log

**What this step means:** Counting the output and reading audit.txt records what was carved, from which offsets and at what size, so the result can be checked and repeated.

```bash
find scalpel_usb -type f
find scalpel_usb -type f ! -name "audit.txt" | wc -l
cat scalpel_usb/audit.txt
```

<img width="817" height="410" alt="Fig 29 Examining the carved output directory and count total carved files" src="https://github.com/user-attachments/assets/bcf03b20-cbfa-4881-a5f3-f4c14e318ce4" />

*Figure 29: Carved output directory and file count.*

**What this shows:** find lists audit.txt plus 17 carved JPEGs (00000000.jpg to 00000016.jpg) in jpg-0-0 and jpg-1-0, and the filtered count is 17.

<img width="971" height="506" alt="Fig 30 reading scalpel_usbaudit txt" src="https://github.com/user-attachments/assets/915870dc-38a1-4552-bdcd-eca768d3c339" />

*Figure 30: Scalpel audit log.*

**What this shows:** audit.txt records the start time (Wed 9 Dec 2026, 20:23:36), the exact command line, the configuration file and, for every carved file, its start offset, Chop status and length. Chop = NO for every entry means Scalpel found a footer within the maximum size, not that the file is complete.


### Step 6e: Inspect the recovered JPEGs

**What this step means:** Opening the carved files shows whether the results are usable evidence. A file that opens is a good sign, but it must also be checked for correct size and boundaries.

```bash
display scalpel_usb/jpg-0-0/00000000.jpg
file scalpel_usb/jpg-1-0/00000016.jpg
```

<img width="1365" height="630" alt="Fig 31 Inspect Recovered JPEGs and Check Integrity" src="https://github.com/user-attachments/assets/4cde6ad9-f7cd-480b-ad91-8bbc593cc0c4" />
*Figure 31: Recovered JPEG displayed.*

**What this shows:** 00000000.jpg opens in ImageMagick and shows the University of Baltimore banner, so a carved image is viewable. file identifies 00000016.jpg as a valid progressive JFIF 1.02 image (750×1334, 3 components).


### Carved files from audit.txt

| File | Start offset | Length (bytes) | End offset (start + length) |
|---|---|---|---|
| 00000000.jpg | 3,897,344 | 3,048,148 | 6,945,492 |
| 00000001.jpg | 5,285,888 | 1,659,604 | 6,945,492 |
| 00000002.jpg | 6,938,624 | 6,868 | 6,945,492 |
| 00000003.jpg | 12,881,920 | 4,256,310 | 17,138,230 |
| 00000004.jpg | 15,427,584 | 4,223,822 | 19,651,406 |
| 00000005.jpg | 17,121,280 | 4,248,530 | 21,369,810 |
| 00000006.jpg | 19,638,272 | 5,229,050 | 24,867,322 |
| 00000007.jpg | 21,358,592 | 5,183,267 | 26,541,859 |
| 00000008.jpg | 335,872 | 4,965,752 | 5,301,624 |
| 00000009.jpg | 425,822 | 4,875,802 | 5,301,624 |
| 00000010.jpg | 3,796,992 | 3,148,500 | 6,945,492 |
| 00000011.jpg | 35,350,242 | 4,210,508 | 39,560,750 |
| 00000012.jpg | 35,590,996 | 3,969,754 | 39,560,750 |
| 00000013.jpg | 36,352,448 | 3,208,302 | 39,560,750 |
| 00000014.jpg | 36,393,610 | 3,167,140 | 39,560,750 |
| 00000015.jpg | 36,571,136 | 2,989,614 | 39,560,750 |
| 00000016.jpg | 36,671,488 | 2,889,262 | 39,560,750 |

The first eight files (00000000 to 00000007) came from the Exif rule (folder jpg-0-0) and the next nine (00000008 to 00000016) from the JFIF rule (folder jpg-1-0). The End offset column was calculated from the audit log.


### Observations on the carved results

- Many carved files share the same end offset: 00000000, 00000001, 00000002 and 00000010 all end at byte 6,945,492; 00000008 and 00000009 end at 5,301,624; and 00000011 to 00000016 all end at 39,560,750. Eight distinct end points produced 17 files, so several carved files are nested inside larger ones.
- This fits the REVERSE option in the rules: Scalpel searches backwards from the 5 MiB limit, so each header is paired with the last ffd9 in that window. That can make a carved file longer than the real image and include other data or images. Thumbnails and internal markers inside a JPEG can add further matches.
- 00000002.jpg is only 6,868 bytes even though its header reports very large dimensions (16550×9313), so it is a fragment or a false positive.
- A file that displays correctly is not proof of an exact boundary: an image viewer stops at the first ffd9, so extra trailing bytes would not be noticed. Chop = NO, a correct display and a matching size must be checked together.


## 6. Limitations

- Overwritten data is permanently lost: once new data replaces the clusters of a deleted file, neither metadata recovery nor carving can bring it back.
- Signature carving assumes a file is stored in one contiguous run. A fragmented file may be cut at an unrelated footer, miss its later fragments or be merged with unrelated data.
- Carving does not recover original file names, MACB timestamps or folder paths; the sequential names (00000000.jpg to 00000016.jpg) replace names such as J_ub_law.jpg. Exif metadata inside an intact image may still survive.
- Scalpel’s REVERSE footer search and the 5 MiB maximum can produce over-long or overlapping files, so each carved file needs its own validation.
- Timestamps in this lab are in EAT (UTC+3); earlier labs used WAT (UTC+1).


## 7. Findings and Conclusion

A JPEG was examined at byte level (header ffd8ffe1, footer ffd9, Exif metadata), converted to hexadecimal and rebuilt bit-for-bit, and an embedded image was carved from a .docx with dd and confirmed against binwalk -e. A FAT16 USB image was verified against its reference checksums, and file system analysis with fls showed the active entries and 29 deleted entries with their original names. Scalpel then carved 17 JPEG files from the raw image without using any file system metadata.

Combining file system analysis (fdisk, fls) with manual carving (xxd, binwalk, dd) and automated carving (scalpel) gives a complete recovery workflow. Automated indicators such as Chop = NO must always be corroborated with file size checks, header and footer inspection, end-offset analysis and visual verification before any evidentiary conclusion is drawn.


## Repository structure

```text
CIP-B102-Lab05_Beatrice_Nduta/
├── README.md                                  # this report
├── B102-Lab05_Beatrice_Nduta_Submission.pdf   # submitted PDF (2-page report + full lab document)
└── screenshots/                               # Figures 1 to 31
    ├── fig01_workspace_setup.png
    ├── fig02_acquire_jpeg.png
    └── ...
```

> `usb_fat_carving.001` (about 119 MiB) and the other evidence files are not included. Download them from the course repository and verify the hashes in the integrity table.
