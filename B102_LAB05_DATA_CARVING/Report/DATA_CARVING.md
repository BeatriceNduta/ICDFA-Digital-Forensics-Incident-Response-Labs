# CIP-B102 Lab 05: Data Carving and Deleted File Recovery



| Field | Details |

| :--- | :--- |

| **Institution** | International Cybersecurity and Digital Forensics Academy (ICDFA) |

| **Course / Lab** | CIP-B102 — Data Carving and Deleted File Recovery |

| **Examiner** | Beatrice Nduta |

| **Environment** | Kali Linux (`kali@kali`) |

| **Acquired Evidence Case** | `Lab05_Data_Carving` (`J_ub_law.jpg`, `File_carving.docx`, `120M.7z` / `usb_fat_carving.001`) |

| **Working Directory** | `~/CIP-B102_Lab05_Beatrice_Nduta/carvinglab` |

| **Date** | December 9, 2026 |



---



## Executive Overview & Principles of Data Carving



This laboratory investigation demonstrates **data carving**, a digital forensics methodology used to extract and reconstruct files or data fragments directly from raw storage media, unallocated space, slack space, or compound container files without relying on file system metadata (such as directory entries, File Allocation Tables, or inodes).



When a file is deleted on standard file systems, its directory entry is typically marked unallocated or removed and its allocated clusters or blocks are returned to free space, while the underlying raw bytes remain on disk until overwritten. Data carving scans raw byte streams for structural boundaries—such as magic header and footer signatures—to reconstruct complete or partial files even when file system structures are damaged, wiped, or unsupported.



---



## Forensic Significance of File Header and Footer Signatures



Operating systems and file browsers frequently rely on file extensions (such as `.jpg`, `.pdf`, or `.docx`), which can be renamed, stripped, or spoofed to conceal evidence. Structured file formats instead begin with recognizable magic bytes and often terminate with defined footers or structural markers:



* **Header Signatures:** Identify the start of a specific file format within a raw byte stream (for example, JPEG files begin with `0xFFD8` followed by format markers such as `Exif` or `JFIF`, while `.docx` files are ZIP containers beginning with PK/ZIP local file headers).

* **Footer & End Markers:** Define where a file's data stream terminates (for example, `0xFFD9` marks the JPEG End of Image marker, or the next internal entry offset bounds an embedded archive stream).

* **Embedded Metadata (Exif / Application Segments):** Provides provenance and timeline context—such as capture timestamps, camera make/model, editing software, and copyright records—helping analysts corroborate authenticity alongside cryptographic hashing.

* **Noise Reduction:** Pairing specific header rules with footer markers confirms true file types, detects extension spoofing, validates file completeness, and prevents over-carving into unrelated adjacent data.



---



## Evidence Integrity Verification Summary



Forensic integrity was maintained by isolating all case artifacts inside `~/CIP-B102_Lab05_Beatrice_Nduta/{carvinglab,evidence,reports,logs,Screenshots}`, directing carved outputs into dedicated subdirectories, and verifying file sizes and cryptographic hashes before and after extraction:



| Evidence / Output Artifact | Size (Bytes) | MD5 Checksum | SHA-1 / SHA-256 Checksum & Verification |

| :--- | :--- | :--- | :--- |

| `J_ub_law.jpg` (Baseline Source) | `1692150` | `83a360ac7f7e0ca318e5bfe39f95f137` | SHA-256: `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` (Verified baseline) |

| `reconstructed.jpg` | `1692150` | `83a360ac7f7e0ca318e5bfe39f95f137` | SHA-256: `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` (Bit-exact match) |

| `File_carving.docx` | `97702` (96 KiB) | `9b1439ffd4a30d86a08299e659210590` | Container verified prior to `dd` and `binwalk -e` carving |

| `cat_again.jpg` & `image1.jpeg` | `85046` | `597cef9fa6bab3b73312e8e274364b04` | SHA-256: `eee248644fe8235ea159514fbe1518af8cb269cf1f76ddba1dfb3a6d94092f24` (Bit-exact match) |

| `120M.7z` | `36720470` | `dfe7b5424e54cd1bf50d5df47aceeb3c` | SHA-1: `2810745018afaa2da31dc17a8eb590fca66eeef7` (Verified via `hashdeep`) |

| `usb_fat_carving.001` | `124780544` | `ba4a1d0ba49f4a6667b00a3b3e85e604` | SHA-1: `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` (Matches reference log) |



---



## Practical Walkthrough & Experimental Results (Tasks 1–6)



### Task 1: Workspace Setup, Block Allocation & Signature Inspection (Figures 1–9)



1. **Working Directory & Evidence Acquisition (`mkdir`, `wget`, `display`):**

   ```bash

   mkdir -p ~/CIP-B102_Lab05_Beatrice_Nduta/{carvinglab,evidence,reports,logs,Screenshots}

   cd ~/CIP-B102_Lab05_Beatrice_Nduta/carvinglab

   wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_file/J_ub_law.jpg

   ls -l J_ub_law.jpg

   display J_ub_law.jpg

   ```

   * **Observation:** Created an isolated folder structure to prevent accidental overwrites, acquired `J_ub_law.jpg` (`1,692,150` bytes), and confirmed via ImageMagick (`display`) that the baseline image depicts the *University of Baltimore School of Law*.

2. **Data Block & File Type Analysis (`debugfs`, `file`):**

   ```bash

   sudo debugfs /dev/sda1

   file J_ub_law.jpg

   ```

   * **Observation:** `debugfs` reported Inode `793719`, size `1,692,150` bytes, `3,312` blocks, and contiguous extent `(0-413):7378034-7378447`. `file` identified `J_ub_law.jpg` as baseline JPEG image data (`1920×1080`, 3 components) with Exif TIFF metadata (`4928×3280`).

3. **Hexadecimal Signature & Exif Metadata Examination (`xxd`, `exiftool`):**

   ```bash

   xxd J_ub_law.jpg | head

   xxd J_ub_law.jpg | tail -n 2

   xxd -l 120 J_ub_law.jpg

   xxd -s 0x19d1f0 J_ub_law.jpg

   xxd -p J_ub_law.jpg | grep -i "ffd8ffe1"

   exiftool J_ub_law.jpg

   ```

   * **Observation:** Confirmed JPEG/Exif header `ffd8 ffe1` (`4578 6966` / `Exif`) at offset `0x00000000` and JPEG footer `ffd9` at offset `0x0019d1f0`. `exiftool` revealed camera make `NIKON CORPORATION`, model `NIKON D4`, editing software `Adobe Photoshop 21.1 (Macintosh)`, modify date `2020:08:20 10:20:05`, and copyright `HOWARD KORN`.



#### Task 1 Screenshots

* **Fig 1 — Working Directory Setup:** `![Fig 1 Working Directory](Screenshots/fig_01_working_dir.png)` *(Directory creation and navigation to `~/CIP-B102_Lab05_Beatrice_Nduta/carvinglab`)*

* **Fig 2 — Acquiring the Image:** `![Fig 2 Acquiring the Image](Screenshots/fig_02_acquire_image.png)` *(Downloading `J_ub_law.jpg` via `wget -q`)*

* **Fig 3 — Acquired Image Display:** `![Fig 3 Acquired Image Display](Screenshots/fig_03_display_law.png)` *(Visual inspection of `J_ub_law.jpg` in ImageMagick)*

* **Fig 4 — Data Units (Blocks) Using `debugfs`:** `![Fig 4 debugfs Blocks](Screenshots/fig_04_debugfs_blocks.png)` *(Inode `793719`, block count `3312`, and extent range)*

* **Fig 5 — Image File Type:** `![Fig 5 Image File Type](Screenshots/fig_05_file_type.png)` *(`file J_ub_law.jpg` output confirming JPEG/Exif format)*

* **Fig 6 — JPEG Header & Footer / First 120 Bytes:** `![Fig 6 JPEG Header and Footer](Screenshots/fig_06_xxd_header_footer.png)` *(`xxd` head, tail, and first 120 bytes inspection)*

* **Fig 8 — Hexadecimal Data from Specified Byte Offsets:** `![Fig 8 Hex Offsets](Screenshots/fig_08_xxd_offsets.png)` *(`xxd -s 0x19d1f0` and `xxd -p | grep -i "ffd8ffe1"`)*

* **Fig 9 — Relevant Exif Metadata:** `![Fig 9 Exif Metadata](Screenshots/fig_09_exiftool.png)` *(`exiftool J_ub_law.jpg` metadata output)*



---



### Task 2: Hexadecimal Conversion & Binary Reconstruction (Figures 10–16)



1. **Plain Hex Export & Signature Search (`xxd -p`, `grep`, `tr`):**

   ```bash

   xxd -p J_ub_law.jpg | grep -i -E "ffd8|ffd9"

   xxd -p J_ub_law.jpg | tr -d '\n'

   xxd -p J_ub_law.jpg > sample_hex.txt

   ```

   * **Observation:** Converted `J_ub_law.jpg` into plain hexadecimal text (`sample_hex.txt`) and located primary and embedded `ffd8`/`ffd9` markers.

2. **Binary Reconstruction & Hash Verification (`xxd -p -r`, `stat`, `sha256sum`, `md5sum`):**

   ```bash

   xxd -p -r sample_hex.txt > reconstructed.jpg

   display reconstructed.jpg

   file reconstructed.jpg

   stat -c "%n: %s bytes" J_ub_law.jpg reconstructed.jpg

   sha256sum J_ub_law.jpg reconstructed.jpg

   md5sum J_ub_law.jpg reconstructed.jpg

   ```

   * **Observation:** `reconstructed.jpg` rendered completely in `display`, retained valid `ffd8ffe1` header and `ffd9` footer bytes, measured `1,692,150` bytes (`1.7M`), and produced identical MD5 (`83a360ac7f7e0ca318e5bfe39f95f137`) and SHA-256 (`238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468`) hashes, proving an exact bit-for-bit reconstruction.



#### Task 2 Screenshots

* **Fig 10 — Plain Hexadecimal Representation:** `![Fig 10 Plain Hex](Screenshots/fig_10_plain_hex.png)` *(`xxd -p J_ub_law.jpg` output)*

* **Fig 11 — Searching File Signatures in Hex Output:** `![Fig 11 Signature Search](Screenshots/fig_11_grep_signatures.png)` *(`xxd -p J_ub_law.jpg | grep -i -E "ffd8|ffd9"`)*

* **Fig 12 — Removing Newlines (`\n`):** `![Fig 12 Remove Newlines](Screenshots/fig_12_tr_newline.png)` *(`xxd -p J_ub_law.jpg | tr -d '\n'`)*

* **Fig 13 — Saving Hexadecimal Representation to Text File:** `![Fig 13 Save Hex Text](Screenshots/fig_13_sample_hex_txt.png)` *(Redirecting plain hex to `sample_hex.txt`)*

* **Fig 14 — Image Reconstruction Using `xxd`:** `![Fig 14 Reconstruct Image](Screenshots/fig_14_xxd_reconstruct.png)` *(`xxd -p -r sample_hex.txt > reconstructed.jpg` and `display`)*

* **Fig 15 — Reconstructed Image Structural Verification:** `![Fig 15 Reconstructed Verification](Screenshots/fig_15_reconstructed_file_xxd.png)` *(`file` and `xxd` header/footer check on `reconstructed.jpg`)*

* **Fig 16 — Comparing File Sizes & Cryptographic Hashes:** `![Fig 16 Hash Comparison](Screenshots/fig_16_hashes_compare.png)` *(`stat`, `sha256sum`, and `md5sum` match across both files)*



---



### Task 3: Manual & Automated Carving from Compound `.docx` Containers (Figures 17–21)



1. **Container Offset Mapping (`binwalk`):**

   ```bash

   wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/File_Carving_Manually/File_carving.docx

   binwalk File_carving.docx

   ```

   * **Observation:** Mapped the internal ZIP entries of `File_carving.docx` and identified `word/media/image1.jpeg` at decimal offset `3882` (`0xF2A`) with compressed and uncompressed size `85,046` bytes, bounded by the next ZIP entry at offset `88980` (`0x15B94`). Accounting for the 52-byte ZIP local file header placed the raw JPEG start at byte `3934` (`3882 + 52 = 3934`, matching `88980 - 3934 = 85046` bytes).

   * **Challenge & Lesson Learned:** Initial commands omitting the underscore (`binwalk File carving.docx`) returned `No such file or directory`; verifying exact filenames with `ls` resolved the issue immediately.

2. **Manual Carving with `dd` vs. Automated Extraction with `binwalk -e`:**

   ```bash

   dd if=File_carving.docx skip=3934 of=cat_again.jpg count=85046 bs=1

   xxd cat_again.jpg | head -2

   xxd cat_again.jpg | tail -2

   display cat_again.jpg

   binwalk -e File_carving.docx

   ls -lh cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg

   sha256sum cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg

   md5sum cat_again.jpg _File_carving.docx.extracted/word/media/image1.jpeg

   ```

   * **Observation:** Both `cat_again.jpg` and `_File_carving.docx.extracted/word/media/image1.jpeg` measured `85,046` bytes (`84K`), verified with valid `ffd8` header and `ffd9` footer signatures, rendered cleanly in `display`, and matched identically with SHA-256 `eee248644fe8235ea159514fbe1518af8cb269cf1f76ddba1dfb3a6d94092f24` and MD5 `597cef9fa6bab3b73312e8e274364b04` (despite a non-fatal `binwalk -e` warning on unrelated XML entries).



#### Task 3 Screenshots

* **Fig 17 — Examining `.docx` Structure Using `binwalk`:** `![Fig 17 binwalk docx](Screenshots/fig_17_binwalk_docx.png)` *(ZIP archive entries and offset `3882` / `0xF2A` for `word/media/image1.jpeg`)*

* **Fig 18 — Embedded Image Data Identification:** `![Fig 18 Embedded Image Data](Screenshots/fig_18_embedded_image.png)` *(Target file and checksum details from `binwalk` scan)*

* **Fig 19 — Starting Byte Offset & Extraction Length (`dd`):** `![Fig 19 Manual dd Carve](Screenshots/fig_19_dd_carve.png)` *(Extracting `85046` bytes starting at `skip=3934` into `cat_again.jpg`)*

* **Fig 20 — Visual Inspection of Carved Image (`cat_again.jpg`):** `![Fig 20 Carved Cat Image](Screenshots/fig_20_display_cat.png)` *(Displaying the carved image in ImageMagick)*

* **Fig 21 — Automated Extraction (`binwalk -e`) & Hash Comparison:** `![Fig 21 binwalk -e Comparison](Screenshots/fig_21_binwalk_extract_hash.png)` *(Comparing `cat_again.jpg` and `_File_carving.docx.extracted/word/media/image1.jpeg`)*



---



### Task 4 & Task 5: Disk Image Verification & FAT16 File System Examination (Figures 22–26)



1. **Archive Extraction & Image Verification (`7z`, `hashdeep`):**

   ```bash

   wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/file_carving/usb_image/120M.7z

   hashdeep -c md5,sha1 120M.7z

   7z l 120M.7z

   7z e 120M.7z

   hashdeep -c md5,sha1 usb_fat_carving.001

   grep "checksum" usb_fat_carving.001.txt

   ```

   * **Observation:** Extracted `usb_fat_carving.001` (`124,780,544` bytes / `119 MiB`) and verified its MD5 (`ba4a1d0ba49f4a6667b00a3b3e85e604`) and SHA-1 (`bcc2d49fd49c9521ecb1739f6542c6bf327375ef`) against `usb_fat_carving.001.txt`.

2. **Partition Layout & Sleuth Kit Inspection (`fdisk`, `fls`):**

   ```bash

   fdisk -l usb_fat_carving.001

   fls -o 128 usb_fat_carving.001

   fls -o 128 usb_fat_carving.001 | grep -v '\*'

   fls -o 128 usb_fat_carving.001 | grep '\*'

   ```

   * **Partition Structure:** DOS disklabel (`0xa1159a00`), `243,712` total sectors (`512` bytes/sector). Partition `usb_fat_carving.001p1` starts at sector **`128`** and ends at `243,711` (`243,584` sectors / `118.9M`) with file system type **`W95 FAT16 (LBA)`** (`Id: e`, bootable `*`).

   * **Allocated Entries:** Volume label `USB`, `System Volume Information`, `.dropbox.device`, `readme.docx`, `readme.txt`, and Sleuth Kit virtual entries (`$MBR`, `$FAT1`, `$FAT2`, `$OrphanFiles`).

   * **Deleted Entries (`*`):** 27 deleted entries including directory `old_File_Carving_files` (`d/d * 13`) and deleted `.bmp`, `.java`, `.doc`, `.gif`, `.html`, `.jpg` (`J_ub_law.jpg`, `J_ub_night.jpg`), `.pst`, `.png`, `.pdf`, `.pptx`, `.rtf`, `.tiff`, `.wav`, and `.zip` files.

3. **Metadata-Based Recovery vs. Signature-Based Data Carving:**

   * **Metadata-based recovery (`fls`, `debugfs`, `icat`):** Relies on file system directory entries, FAT chains, or inodes to locate clusters while preserving original filenames, directory paths, and file system timestamps when intact, but fails if metadata structures are damaged, wiped, or reused.

   * **Signature-based data carving (`dd`, `scalpel`):** Ignores file system metadata and scans raw data units for magic header and footer signatures, enabling recovery from unallocated or corrupted media, but cannot directly recover original filenames or directory hierarchy and can struggle with fragmented files.



#### Task 4 & Task 5 Screenshots

* **Fig 22 — Image Acquisition & Hashing (`120M.7z`):** `![Fig 22 Acquire and Hash 120M.7z](Screenshots/fig_22_120m_hash.png)` *(File size and `hashdeep -c md5,sha1 120M.7z`)*

* **Fig 23 — Archive Listing & Extraction (`7z`):** `![Fig 23 7z List and Extract](Screenshots/fig_23_7z_extract.png)` *(`7z l` and `7z e 120M.7z` extracting `usb_fat_carving.001`)*

* **Fig 24 — Verifying `usb_fat_carving.001` & Partition Table:** `![Fig 24 Verify Image and fdisk](Screenshots/fig_24_verify_fdisk.png)` *(`hashdeep` verification and `fdisk -l` showing partition start sector `128`, `W95 FAT16 (LBA)`)*

* **Fig 25 — Partition Layout & File System Entries (`fls`):** `![Fig 25 fls Entries](Screenshots/fig_25_fls_all.png)` *(`fls -o 128 usb_fat_carving.001` output)*

* **Fig 26 — Allocated vs. Deleted (`*`) Entries:** `![Fig 26 Allocated vs Deleted](Screenshots/fig_26_fls_allocated_deleted.png)` *(Filtering active vs. deleted entries with `grep`)*



---



### Task 6: Automated Signature Carving Using Scalpel (Figures 26–31)



1. **Configuration & Execution (`scalpel.conf`, `scalpel`):**

   ```bash

   grep -n -C 2 "jpg" /etc/scalpel/scalpel.conf

   sudo sed -i '/^[[:space:]]*#[[:space:]]*jpg[[:space:]]/s/^[[:space:]]*#[[:space:]]*//' /etc/scalpel/scalpel.conf

   scalpel -c /etc/scalpel/scalpel.conf -o scalpel_usb usb_fat_carving.001

   find scalpel_usb -type f

   find scalpel_usb -type f ! -name "audit.txt" | wc -l

   cat scalpel_usb/audit.txt

   file scalpel_usb/jpg*/*.jpg

   display scalpel_usb/jpg-0-0/00000000.jpg

   ```

   * **Observation:** Uncommented lines 87–88 in `/etc/scalpel/scalpel.conf` (`\xff\xd8\xff???Exif` and `\xff\xd8\xff???JFIF`, footer `\xff\xd9`, max size `5,242,880` bytes). Scalpel completed in 1 second and carved **17** JPEG files (`Chop = NO` across all entries in `scalpel_usb/audit.txt`), sorted into `jpg-0-0/` (8 Exif JPEGs) and `jpg-1-0/` (9 JFIF JPEGs).



| Carved File | Subdirectory | Start Offset (Bytes) | Length (Bytes) | `Chop` | Format & Inspection Notes (`file` / `display`) |

| :--- | :--- | :--- | :--- | :--- | :--- |

| `00000000.jpg` | `jpg-0-0/` | `3897344` | `3048148` | `NO` | Exif JPEG (Photoshop 21.1, `1920×1080`; verified **complete** in `display`) |

| `00000001.jpg` | `jpg-0-0/` | `5285888` | `1659604` | `NO` | Exif JPEG (Photoshop 21.1, `1920×1080`) |

| `00000002.jpg` | `jpg-0-0/` | `6938624` | `6868` | `NO` | Exif JPEG (header reports `16550×9313`, short `6,868`-byte length) |

| `00000003.jpg` | `jpg-0-0/` | `12881920` | `4256310` | `NO` | Exif JPEG (Photoshop 21.1, `1920×1080`) |

| `00000004.jpg` | `jpg-0-0/` | `15427584` | `4223822` | `NO` | Exif JPEG (Nikon D4, `1920×1080` / TIFF `4928×3280`) |

| `00000005.jpg` | `jpg-0-0/` | `17121280` | `4248530` | `NO` | Exif JPEG (Photoshop 21.1, `1920×1080`) |

| `00000006.jpg` | `jpg-0-0/` | `19638272` | `5229050` | `NO` | Exif JPEG (Photoshop 21.1, `1920×1080`) |

| `00000007.jpg` | `jpg-0-0/` | `21358592` | `5183267` | `NO` | Exif JPEG (`1920×1080`) |

| `00000008.jpg` | `jpg-1-0/` | `335872` | `4965752` | `NO` | JFIF 1.01 JPEG (`360×540`) |

| `00000009.jpg` | `jpg-1-0/` | `425822` | `4875802` | `NO` | JFIF 1.01 JPEG (`360×540`) |

| `00000010.jpg` | `jpg-1-0/` | `3796992` | `3148500` | `NO` | JFIF 1.01 progressive JPEG (`618×927`) |

| `00000011.jpg` | `jpg-1-0/` | `35350242` | `4210508` | `NO` | JFIF 1.01 JPEG (Snipaste, `1667×762`) |

| `00000012.jpg` | `jpg-1-0/` | `35590996` | `3969754` | `NO` | JFIF 1.01 JPEG (Snipaste, `604×158`) |

| `00000013.jpg` | `jpg-1-0/` | `36352448` | `3208302` | `NO` | JFIF 1.01 JPEG (`256×144`) |

| `00000014.jpg` | `jpg-1-0/` | `36393610` | `3167140` | `NO` | JFIF 1.01 JPEG (`256×144`) |

| `00000015.jpg` | `jpg-1-0/` | `36571136` | `2989614` | `NO` | JFIF 1.02 progressive JPEG (`750×1334`) |

| `00000016.jpg` | `jpg-1-0/` | `36671488` | `2889262` | `NO` | JFIF 1.02 progressive JPEG (`750×1334`, 3 components) |



#### Task 6 Screenshots

* **Fig 26 — Scalpel Configuration & JPEG Rules:** `![Fig 26 Scalpel Config](Screenshots/fig_26_scalpel_conf.png)` *(Uncommenting JPEG rules in `/etc/scalpel/scalpel.conf`)*

* **Fig 28 — Output Directory & Carving `usb_fat_carving.001`:** `![Fig 28 Scalpel Run](Screenshots/fig_28_scalpel_run.png)` *(Scalpel execution carving 17 files in 1 second)*

* **Fig 29 — Carved File Count & Directory Listing:** `![Fig 29 Carved File Count](Screenshots/fig_29_scalpel_find_count.png)` *(`find scalpel_usb` confirming 17 carved files)*

* **Fig 30 — Reading `scalpel_usb/audit.txt`:** `![Fig 30 Scalpel Audit Log](Screenshots/fig_30_scalpel_audit.png)` *(Offsets, lengths, and `Chop = NO` entries)*

* **Fig 31 — Inspecting Recovered JPEGs (`00000000.jpg`):** `![Fig 31 Inspect Carved JPEG](Screenshots/fig_31_display_00000000.png)` *(Visual check of carved `00000000.jpg` in ImageMagick)*



---



## Task 7: Forensic Analysis, Limitations & Conclusions



### 1. Recovered Files & Forensic Observations

* **Complete Visual Reconstruction:** Opening `scalpel_usb/jpg-0-0/00000000.jpg` in `display` confirmed a complete, uncorrupted graphic banner reading *"UNIVERSITY OF BALTIMORE 1925"* alongside sculpture artwork.

* **Anomalous Sizes & Overlapping Byte Ranges:** Although `audit.txt` reported `Chop = NO` for all 17 files, `00000002.jpg` measured only `6,868` bytes despite a `16550×9313` header dimension, and several byte ranges overlapped (for example, `00000008.jpg` at offset `335872` with length `4965752` spans across `00000009.jpg` at offset `425822` with length `4875802`). This occurs when embedded thumbnails or internal JPEG markers trigger secondary matches inside a larger file's byte range.



### 2. Limitations of Recovering Deleted, Fragmented, or Overwritten Files

* **Overwritten Data:** Once new files write over unallocated clusters or sectors, the original data bytes are permanently destroyed and cannot be recovered by either metadata tools or carvers.

* **Fragmented Files:** Sequential signature carving assumes contiguous cluster allocation between header and footer markers. If a file is fragmented across non-contiguous sectors, a carver may stop prematurely at an unrelated footer, omit trailing fragments, or merge unrelated data into the carved artifact.

* **Damaged Headers/Footers or Compressed Containers:** If header bytes are corrupted, compressed inside unextracted streams, or lack explicit end markers, signature carving can fail or miscalculate file boundaries.



### 3. Limitations Associated with Original File Names & File System Metadata

* **Loss of Original Filenames & Paths:** Pure signature carving assigns sequential synthetic filenames (`00000000.jpg`–`00000016.jpg` inside `jpg-0-0` and `jpg-1-0`) rather than original names such as `J_ub_law.jpg` or `J_ub_night.jpg`, and loses folder hierarchy context.

* **Missing File System Metadata:** File system MACB timestamps (creation, modification, access, and entry-modified records) and allocation states are not preserved in carved output files, although internal format metadata (such as Exif tags) may still survive within intact files.



### 4. Overall Findings & Conclusions

Combining file system metadata examination (`fdisk` and `fls`) with manual byte-level extraction (`xxd`, `binwalk`, `dd`) and automated signature carving (`scalpel`) provides a rigorous, defense-in-depth forensic recovery workflow. File system inspection identified the exact FAT16 partition offset (sector `128`) and preserved original filenames for surviving deleted directory entries, while manual and automated carving reconstructed bit-exact and visually complete image evidence (`reconstructed.jpg`, `cat_again.jpg`, and `00000000.jpg`) verified via cryptographic hashing. Ultimately, automated audit log indicators such as `Chop = NO` must always be corroborated with file size analysis, header inspection, and visual verification (`file` and `display`) before drawing evidentiary conclusions.



#### Reference Screenshots for Task 7 Verification

* **Task 7 Visual & Structural Evidence:** `![Fig 31 Inspect Carved JPEG](Screenshots/fig_31_display_00000000.png)` and `![Fig 30 Scalpel Audit Log](Screenshots/fig_30_scalpel_audit.png)` *(Supporting visual completeness of `00000000.jpg`, size/offset anomalies such as `00000002.jpg`, and `Chop = NO` audit records)*
