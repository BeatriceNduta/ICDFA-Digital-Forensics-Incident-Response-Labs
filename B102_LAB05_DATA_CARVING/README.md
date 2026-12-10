# CIP-B102 Lab 05 Report: Data Carving and Deleted File Recovery

**Student:** Beatrice Nduta  
**Course:** CIP-B102 Foundations of Computer and Digital Forensics (ICDFA)  
**Examination dates:** 8 to 9 December 2026  
**Environment:** Kali Linux VM, system clock in EAT (UTC+3)

> Educational lab work on authorised training files. The evidence files are from the course repository and are not included here.

## Contents

1. [Objective and scope](#1-objective-and-scope)
2. [Tools and evidence integrity](#2-tools-and-evidence-integrity)
3. [Procedure, what each step means and results](#3-procedure-what-each-step-means-and-results)
4. [Findings, limitations and conclusion](#4-findings-limitations-and-conclusion)
5. [Evidence index](#5-evidence-index)
6. [Selected evidence](#6-selected-evidence)
7. [Repository structure](#7-repository-structure)

---

## 1. Objective and scope

This lab applies **data carving**: extracting and rebuilding files directly from raw data without using file system metadata. I examined a JPEG at byte level, rebuilt it from hexadecimal, carved an image out of a Word document by hand, verified a FAT16 USB image, listed its deleted files with The Sleuth Kit and carved JPEGs with Scalpel.

Evidence was preserved by working in a dedicated case folder, on working copies, with hashes checked before and after each extraction:

```text
~/CIP-B102_Lab05_Beatrice_Nduta/{carvinglab,evidence,reports,logs,Screenshots}
```

## 2. Tools and evidence integrity

**Tools:** `wget`, `ls`, `display`, `file`, `xxd`, `grep`, `tr`, `exiftool` 13.55, `debugfs`, `binwalk`, `dd`, 7-Zip 26.01, `hashdeep` 1.0, `md5sum`, `sha256sum`, `stat`, `fdisk`, `fls` (The Sleuth Kit), `scalpel` 1.60.

| Artifact | Size (bytes) | MD5 | SHA-1 or SHA-256 |
|---|---|---|---|
| `J_ub_law.jpg` and `reconstructed.jpg` | 1,692,150 | `83a360ac7f7e0ca318e5bfe39f95f137` | SHA-256 `238ff34393c50e52c0e8b14fcff8ec7dc29e23914dbc435f8ef998d172a91468` (identical) |
| `File_carving.docx` | 97,702 | `9b1439ffd4a30d86a08299e659210590` | Not recorded |
| `cat_again.jpg` and `image1.jpeg` | 85,046 | `597cef9fa6bab3b73312e8e274364b04` | SHA-256 `eee248644fe8235ea159514fbe1518af8cb269cf1f76ddba1dfb3a6d94092f24` (identical) |
| `120M.7z` | 36,720,470 | `dfe7b5424e54cd1bf50d5df47aceeb3c` | SHA-1 `2810745018afaa2da31dc17a8eb590fca66eeef7` |
| `usb_fat_carving.001` | 124,780,544 | `ba4a1d0ba49f4a6667b00a3b3e85e604` | SHA-1 `bcc2d49fd49c9521ecb1739f6542c6bf327375ef` (verified against reference file) |

## 3. Procedure, what each step means and results

| Task | What I did (key commands) | What it means | Result |
|---|---|---|---|
| **1. JPEG structure** (Figs 1-9) | Case folder; `wget` J_ub_law.jpg; `debugfs`; `file`; `xxd` header, footer, first 120 bytes and offsets; `exiftool` | A separate case folder protects evidence. `file` and `xxd` confirm the true type from the magic bytes (FF D8 start, FF D9 end). Metadata shows provenance but can be forged. | Exif JPEG, 1,692,150 bytes, one contiguous extent of 414 blocks; header `ffd8ffe1`, footer `ffd9`; NIKON D4, Photoshop 21.1 |
| **2. Hex and rebuild** (Figs 10-16) | `xxd -p`; `grep -E "ffd8\|ffd9"`; `tr -d '\n'`; save to `sample_hex.txt`; `xxd -p -r`; compare hashes | Hex makes every byte searchable; removing newlines stops a signature being split. Matching hashes prove nothing was lost. | `reconstructed.jpg` identical in size, MD5 and SHA-256 |
| **3. Embedded carving** (Figs 17-21) | `binwalk File_carving.docx`; `dd skip=3934 count=85046 bs=1`; `binwalk -e`; hash compare | A .docx is a ZIP of files. Offset and length let `dd` cut the embedded image exactly; `binwalk -e` is an independent check. | `image1.jpeg` at offset 3882 (data at 3934), 85,046 bytes; both methods bit-identical |
| **4. Image verification** (Figs 22-24) | `hashdeep` on 120M.7z; `7z l` and `7z e`; `hashdeep` and `grep` on usb_fat_carving.001 | Hashing before and after extraction proves the image is intact before analysis. | MD5 and SHA-1 of usb_fat_carving.001 verified against reference |
| **5. FAT16 analysis** (Figs 25-26) | `fdisk -l`; `fls -o 128`; `grep` for allocated and deleted (`*`) entries | The partition offset (sector 128) is needed to read the file system; deleted entries keep their names and are recovery candidates. | FAT16 (Id e), 243,584 sectors; 5 allocated entries and 29 deleted (28 files, 1 folder) |
| **6. Scalpel** (Figs 27-31) | Enable jpg rules (lines 87-88); `scalpel -c ... -o scalpel_usb`; `find` and `cat audit.txt`; `display` | Scalpel carves only enabled types, from raw bytes, with no file system needed. The audit log records what was carved so the run can be repeated. | 17 JPEGs carved in 1 second (8 Exif, 9 JFIF); `00000000.jpg` and `00000016.jpg` checked |

## 4. Findings, limitations and conclusion

**Metadata-based recovery vs carving:** `fls` and `debugfs` use directory entries, FAT chains or inodes, so they keep names, sizes and times but fail when metadata is wiped or reused. Carving (`dd`, `scalpel`) scans raw bytes for headers and footers, so it works on unallocated or damaged media but loses names and timestamps and struggles with fragmented files.

**Audit-log analysis:** adding each file's start offset and length shows many carved files end at the same byte:

| Carved files | Common end offset |
|---|---|
| 00000000, 00000001, 00000002, 00000010 | 6,945,492 |
| 00000008, 00000009 | 5,301,624 |
| 00000011 to 00000016 | 39,560,750 |

Eight end points produced 17 files, so several carved files are nested inside larger ones. This fits the `REVERSE` option in the Scalpel rules (the footer is searched backwards from the 5 MiB maximum), which can make a carved file longer than the real image. `00000002.jpg` is only 6,868 bytes, so it is a fragment or false positive. `Chop = NO` therefore does not prove a file is complete.

**Limitations:**

- Overwritten data is lost.
- Carving assumes contiguous storage, so fragmented files may be cut or merged.
- File names, MACB times and folders are not recovered.
- Each carved file needs separate validation.
- Times are in EAT (UTC+3).

**Conclusion:** JPEG signatures, hexadecimal reconstruction, manual and automated carving and file system analysis together form a complete recovery workflow. Every result was verified by hash, and automated indicators must be corroborated by size checks, header and footer inspection and visual review before conclusions are drawn.

## 5. Evidence index

Each figure number links to its screenshot.

| # | Required evidence | Figures |
|---|---|---|
| 1 | Laboratory environment and required tools | [1](screenshots/fig01_workspace_setup.png) (plus the tools list in section 2) |
| 2 | JPEG file identification | [5](screenshots/fig05_file_command_jpeg.png) |
| 3 | Hexadecimal examination of headers and footers | [6](screenshots/fig06_hex_header_footer.png), [7](screenshots/fig07_first_120_bytes.png), [8](screenshots/fig08_hex_from_offsets.png) |
| 4 | Hexadecimal conversion and binary reconstruction | [10](screenshots/fig10_plain_hex_dump.png), [11](screenshots/fig11_search_signatures_in_hex.png), [12](screenshots/fig12_newlines_removed.png), [13](screenshots/fig13_hex_saved_to_file.png), [14](screenshots/fig14_reconstruct_with_xxd.png) |
| 5 | Original and reconstructed file verification | [15](screenshots/fig15_verify_reconstructed_signatures.png), [16](screenshots/fig16_original_vs_reconstructed_hashes.png) |
| 6 | Embedded file identification with Binwalk | [17](screenshots/fig17_binwalk_docx_structure.png), [18](screenshots/fig18_binwalk_embedded_image.png) |
| 7 | Embedded image extraction with dd | [19](screenshots/fig19_dd_carve_embedded_jpeg.png) |
| 8 | Successfully extracted image | [20](screenshots/fig20_carved_image_display.png) |
| 9 | Alternative extraction with Binwalk | [21](screenshots/fig21_binwalk_extract_and_compare.png) |
| 10 | Downloaded forensic USB image archive | [22](screenshots/fig22_usb_archive_download_hash.png) |
| 11 | MD5 and SHA-1 hash calculations | [22](screenshots/fig22_usb_archive_download_hash.png), [24](screenshots/fig24_verify_disk_image_hashes.png) |
| 12 | Archive extraction and checksum verification | [23](screenshots/fig23_extract_7z_archive.png), [24](screenshots/fig24_verify_disk_image_hashes.png) |
| 13 | Disk partition and file system examination | [25](screenshots/fig25_partition_layout_fls.png) |
| 14 | Deleted file identification with The Sleuth Kit | [25](screenshots/fig25_partition_layout_fls.png), [26](screenshots/fig26_allocated_vs_deleted_entries.png) |
| 15 | Scalpel configuration | [27](screenshots/fig27_scalpel_configuration.png) |
| 16 | Successful file carving with Scalpel | [28](screenshots/fig28_scalpel_run.png) |
| 17 | Recovered files and output directory structure | [29](screenshots/fig29_carved_file_count.png) |
| 18 | Copy of the Scalpel audit log | [30](screenshots/fig30_scalpel_audit_log.png) (screenshot; the original `audit.txt` should be added to the repository) |
| 19 | At least two recovered JPEG images | [31](screenshots/fig31_recovered_jpeg_display.png), [29](screenshots/fig29_carved_file_count.png) |
| 20 | Discussion of findings, limitations and conclusions | - (sections 4 to 6 of this report) |

## 6. Selected evidence

<img width="747" height="332" alt="Fig 16 Image hashes" src="https://github.com/user-attachments/assets/0782c6c3-0931-4fed-b4e6-79b5d1424ead" />

*Figure 16: Original and reconstructed JPEG: identical size and hashes.*

<img width="688" height="320" alt="Fig 21 binwalk -e extraction for image comparison" src="https://github.com/user-attachments/assets/cb8ecde3-7a49-4977-9a03-0b6b410424a2" />

*Figure 21: dd carve and binwalk -e output: identical hashes.*

<img width="1347" height="461" alt="Fig 28 Output Directory and Carve usb_fat_carving 001" src="https://github.com/user-attachments/assets/3504119a-d1c1-4940-a942-ea53e88f7502" />

*Figure 28: Scalpel run: 8 Exif and 9 JFIF files, 17 carved.*

<img width="1365" height="630" alt="Fig 31 Inspect Recovered JPEGs and Check Integrity" src="https://github.com/user-attachments/assets/bcd271b5-4d1c-41ef-9b58-9999478a4c29" />

*Figure 31: Recovered JPEG 00000000.jpg displayed.*

## 7. Repository structure

```text
CIP-B102-Lab05_Beatrice_Nduta/
├── README.md                                       # this report
├── B102-Lab05_Beatrice_Nduta_Report_2page.pdf      # the 2-page report (PDF)
└── screenshots/                                    # Figures 1 to 31
    ├── fig01_workspace_setup.png
    ├── fig02_acquire_jpeg.png
    └── ...
```

> The evidence files (`J_ub_law.jpg`, `File_carving.docx`, `120M.7z` and the 119 MiB image `usb_fat_carving.001`) are not included. Download them from the course repository and verify the hashes in section 2.
