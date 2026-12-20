# CIP-B102 Lab 06 — Digital Forensic Investigation Report: Steganography and Hidden Data Concealment, Detection and Recovery

**Prepared by:** Beatrice Nduta
**Registration Number:** C11/26/PCDFIR/17016
**Course:** CIP-B102 — Foundations of Computer and Digital Forensics (ICDFA)
**Date of Submission:** 20 December 2026

> Educational lab work conducted in an authorised, isolated Kali Linux environment. Evidence image files and text payloads are not included in this repository — all findings are fully supported by the command output, cryptographic hash values, and screenshots documented below.

---

## Contents

1. [Executive Summary](#1-executive-summary)
2. [Investigation Objectives](#2-investigation-objectives)
3. [Scope of Investigation](#3-scope-of-investigation)
4. [Laboratory Environment and Tools](#4-laboratory-environment-and-tools)
5. [Evidence Identification and Preservation](#5-evidence-identification-and-preservation)
6. [Investigation Methodology](#6-investigation-methodology)
7. [Steganographic Concealment and Extraction Procedures](#7-steganographic-concealment-and-extraction-procedures)
8. [Forensic Examination and Comparative Analysis](#8-forensic-examination-and-comparative-analysis)
9. [Authorised Passphrase Recovery](#9-authorised-passphrase-recovery)
10. [Investigation Findings: Independently Supplied Evidence](#10-investigation-findings-independently-supplied-evidence)
11. [Cryptographic Integrity Verification](#11-cryptographic-integrity-verification)
12. [Technical Limitations](#12-technical-limitations)
13. [Conclusion and Recommendations](#13-conclusion-and-recommendations)
14. [References](#14-references)
15. [Appendices and Supporting Evidence](#15-appendices-and-supporting-evidence)
16. [Repository structure](#16-repository-structure)

---

## 1. Executive Summary

This report documents a controlled digital forensic investigation into steganographic data concealment, conducted within an isolated Kali Linux laboratory environment. The investigation reproduced a suspected concealment technique by embedding a text file containing identifying information within a bitmap (BMP) carrier image using Steghide, then applied forensic examination, comparative analysis, authorised passphrase recovery, and cryptographic integrity verification to assess the detectability and recoverability of the concealed data.

All structural and metadata-level comparisons between the original and modified images showed no observable difference; the only reliable indicator of concealment was a cryptographic hash mismatch. Authorised dictionary-based passphrase recovery using StegSeek succeeded instantly against a known, deliberately weak passphrase, but is shown to be fundamentally limited by wordlist coverage rather than computational strength. An independently supplied evidence image was separately examined and, through a combination of hash comparison and exhaustive dictionary attack (including the full RockYou wordlist), was conclusively determined to contain no concealed data. All findings in this report are supported by command output, cryptographic hash values and screenshot evidence; no results were fabricated or assumed.

## 2. Investigation Objectives

Upon completion of this investigation, the following objectives were addressed:

- Explain the principles of digital steganography and Least Significant Bit (LSB) substitution.
- Prepare and preserve digital image evidence using cryptographic hashing.
- Embed a data file within a supported image using Steghide.
- Examine and compare original and steganographic image files.
- Extract concealed information using appropriate forensic tools.
- Perform authorised dictionary-based passphrase recovery using StegSeek against laboratory-generated evidence.
- Verify the integrity of recovered information.
- Produce a professional digital forensic investigation report.

## 3. Scope of Investigation

**Scenario:** a digital forensic investigation involving suspected unauthorised information concealment identified an image file that may contain embedded confidential data, suspected to use steganographic techniques. Acting as a Digital Forensics Analyst, the author reproduced the suspected concealment technique in a controlled laboratory environment, examined a supplied image, identified and extracted hidden information, performed authorised dictionary-based passphrase recovery, and documented findings while maintaining forensic evidence integrity.

All investigative activities were conducted exclusively on laboratory-supplied evidence or learner-generated files within an authorised, isolated Kali Linux virtual environment. No third-party systems, networks, or data were accessed. StegSeek was used only against self-generated test evidence and the course-supplied evidence image, consistent with the lab's academic integrity and ethical requirements.

## 4. Laboratory Environment and Tools

| Field | Details |
|---|---|
| Institution | International Cybersecurity and Digital Forensics Academy (ICDFA) |
| Course | CIP-B102 — Foundations of Computer and Digital Forensics (Steganography) |
| Examiner | Beatrice Nduta — Registration Number C11/26/PCDFIR/17016 |
| Environment | Kali Linux virtual machine (kali@kali) |
| Tools used | Steghide 0.6.0, StegSeek 0.6, exiftool 13.55, `file`, `xxd`, `cmp`, `diff`, `sha256sum`, `md5sum`, `stat`, `wget`, ImageMagick (`display`) |
| Evidence images | `_tower_original_image_for_lab.bmp` (original carrier, course-supplied); `supplied_evidence_image.bmp` (independently supplied evidence, Task 6) |
| Working directory | `~/CIP-B102-Lab06_Beatrice_Nduta/` (sub-folders: evidence, working, recovered, reports, screenshots) |
| Date of work | 20 December 2026 |

*Table 1: Laboratory environment and tool summary.*

## 5. Evidence Identification and Preservation

A dedicated, isolated case directory structure was created to physically separate original evidence from working copies, recovered artefacts and reports, in accordance with forensic best practice:

```bash
mkdir -p ~/CIP-B102-Lab06_Beatrice_Nduta/{evidence,working,recovered,reports,screenshots}
```

<img width="1349" height="359" alt="Fig 1 working dir and image download" src="https://github.com/user-attachments/assets/c27ba4ca-4570-40b4-a168-1e695f625d25" />

*Figure 1: Laboratory working directory created and the course-supplied carrier image (`_tower_original_image_for_lab.bmp`) downloaded.*

The original evidence file's name, size, type and cryptographic hashes were recorded before any further handling:

<img width="870" height="387" alt="Fig 2 image details" src="https://github.com/user-attachments/assets/227250a5-cbc2-4643-be34-bb978d9ab7a5" />

*Figure 2: Original carrier image details — file name, size (9,277,494 bytes), BMP type (1365×2265×24), SHA-256 (`6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db`) and MD5 (`7f77e02253d5ae6426c4d0c932325ae3`) hashes recorded via `sha256sum`, `md5sum` and `stat`.*

The original evidence file was then set to read-only, and all subsequent work was performed exclusively on a working copy:

<img width="748" height="386" alt="Fig 3 image permissions" src="https://github.com/user-attachments/assets/880c7ca5-b040-4849-b441-29a2b415541a" />

*Figure 3: Original evidence preserved as read-only (`chmod a-w`); a working copy (`carrier.bmp`) created for all further analysis.*

**Procedural note:** the working copy (`carrier.bmp`) initially inherited the read-only permission from the original evidence file via `cp`. Working copies require write access to be deliberately restored (`chmod u+w`) before any tool that modifies the file (such as Steghide) can be used, while the original evidence file must never regain write access. This distinction is documented in Figure 3 and was applied consistently throughout the investigation.

## 6. Investigation Methodology

The investigation followed a structured, reproducible methodology consistent with standard digital forensic process:

- **Identification:** acquire and document the evidence image prior to any analysis.
- **Preservation:** hash the original evidence, lock it read-only, and work only on verified copies.
- **Concealment reproduction:** embed a known payload using Steghide to create a controlled steganographic specimen for comparative study.
- **Examination:** compare the original and modified images using file-type, metadata, structural and cryptographic techniques.
- **Extraction:** recover the concealed payload using the known passphrase, and separately via authorised dictionary-based passphrase recovery.
- **Verification:** confirm recovered data integrity via cryptographic hash comparison against the pre-embedding original.
- **Independent evidence analysis:** apply the same methodology, blind, to an independently supplied evidence image.
- **Reporting:** document every command, result, anomaly and limitation encountered.

**Background — LSB substitution and Steghide:** Least Significant Bit (LSB) substitution conceals data by replacing the lowest-order bit of pixel colour values with bits of a hidden payload. Because the least significant bit changes a colour value by at most 1 out of 256, the image appears visually unchanged. Steghide extends this principle by encrypting the payload with a passphrase-derived key and distributing it pseudo-randomly across the carrier's pixel data, rather than sequentially, which defeats naive sequential or purely visual detection methods.

## 7. Steganographic Concealment and Extraction Procedures

### 7.1 Concealment (Task 2)

A text file containing the examiner's full name, registration number and a unique laboratory reference identifier was created, and its SHA-256 hash recorded prior to embedding:

<img width="912" height="364" alt="Fig 4 text file and hashing" src="https://github.com/user-attachments/assets/d231fee5-2d57-4d38-b000-e7479488f6fc" />

*Figure 4: Confidential text file (`secret.txt`) created with identifying details; original SHA-256 hash recorded (`5bfff5b397897c35954413e6284de39f0b31072343fe81b394fa12a9af815854`).*

Steghide was used to embed the text file within a copy of the carrier image, protected by a controlled laboratory passphrase, saving the result as a separate file (`stego_image.bmp`) without modifying the original carrier:

<img width="772" height="365" alt="Fig 5 Steghide for file embeding" src="https://github.com/user-attachments/assets/3e186930-129a-45ec-8b02-314237acbe25" />

*Figure 5: Steghide embedding command and successful result.*

**Procedural issue encountered and corrected:** the initial embedding command used double quotes around a passphrase containing an exclamation mark (`"CIPB102Lab06!"`), which triggered bash history expansion and produced an incomplete shell parse (visible as the `dquote>` continuation prompt in Figure 5). Although Steghide reported successful embedding, the subsequent extraction attempt using the intended passphrase failed, indicating the embedded passphrase did not match what was intended. The issue was resolved by regenerating `stego_image.bmp` from a fresh copy of `carrier.bmp` and re-running the embed command with the passphrase enclosed in single quotes (`'CIPB102Lab06!'`), which are not subject to bash history expansion. The corrected file's SHA-256 hash is `3990b427d9b5eb42960b44a02230c7647f7e692aa6e2a5214f728489c35b9dd8`, and this is the file against which Task 4 extraction (Section 9) was successfully performed.

### 7.2 Extraction (Task 4)

The corrected `stego_image.bmp` was examined and the concealed file extracted using the known laboratory passphrase:

```bash
steghide extract -sf stego_image.bmp -p 'CIPB102Lab06!' -xf ../recovered/secret_recovered.txt
```

A byte-level comparison (`diff`) between the original `secret.txt` and the recovered file returned no differences, confirming exit code 0 (full byte-for-byte equivalence). This is documented in full in Section 11 (Cryptographic Integrity Verification).

## 8. Forensic Examination and Comparative Analysis

> **Note on evidence version:** the comparative analysis below was performed against the initial `stego_image.bmp` (SHA-256 `99eefdaaf99388397b2275c2f089e25c8cec223bdd259498d1b05a8ab940d95e`), generated before the passphrase-quoting correction described in Section 7.1. All structural properties discussed (size, BMP header, metadata fields) are identical between this version and the corrected version used in Task 4, as both were generated by Steghide's LSB-embedding process against the same carrier image; only the embedded passphrase and resulting pixel-level content differ between the two generations. The quantitative findings below (file size, header integrity, byte-difference count) therefore remain structurally valid and representative.

<img width="1049" height="359" alt="Fig 6 File comparison" src="https://github.com/user-attachments/assets/593f4417-2835-497f-a7d0-c37ba461522b" />

*Figure 6: File size, file type (`file` command) and BMP header comparison (`xxd`) between `carrier.bmp` and `stego_image.bmp` — file sizes and header bytes are identical.*

![Figure 7: Full exiftool metadata comparison](screenshots/fig07_exiftool_metadata_compare.png)

*Figure 7: Full `exiftool` metadata comparison — every structural field (dimensions, bit depth, compression, resolution, colour settings) is identical between the two files; only file-system Modified and Change timestamps differ.*

<img width="746" height="828" alt="Fig 8 metadata" src="https://github.com/user-attachments/assets/de42b13d-745b-4b7e-8ee4-b5881efcc119" />

*Figure 8: SHA-256 hash comparison (completely different) and byte-level difference analysis — `cmp -l` reports 1,374 of 9,277,494 bytes differ (approximately 0.015%); `cmp` reports the first differing byte at offset 29,141, well past the 54-byte BMP header.*

### 8.1 Identified Anomalies

No anomalies were observable through file size, metadata, structural header inspection, or visual inspection (both images were opened with ImageMagick's `display` and found visually indistinguishable). The only detectable anomaly across all examination methods was the cryptographic hash mismatch.

### 8.2 Discussion: Effectiveness and Limitations of Detection Methods

- **Metadata analysis** is ineffective against Steghide-based LSB concealment. Every structural and descriptive metadata field (dimensions, bit depth, compression, colour table, resolution) was identical between the two files. Steghide deliberately avoids modifying header-level metadata, so analysis relying on EXIF/BMP header fields alone will miss the concealment entirely. The only metadata difference found (file-system Modified/Change timestamps) is circumstantial — it shows that a file was written at a given time, not what was embedded, and is trivially alterable with `touch`.
- **Visual inspection** is ineffective for a complex, high-detail photographic carrier. The human eye cannot reliably detect single-bit changes distributed across approximately 0.015% of pixel bytes; the image's natural texture, shadows and gradients provide effective camouflage for LSB noise. Visual inspection would only become useful against flat, low-detail or synthetically generated carriers, where LSB tampering can produce visible speckling.
- **Cryptographic hash comparison** is the only fully reliable detection method demonstrated. Despite identical size, header bytes and metadata, the SHA-256 hashes diverged completely — the expected avalanche effect of a cryptographic hash function, where even a single-bit change produces a completely unrelated digest. This makes hashing the definitive test for whether a file has been altered, though it cannot by itself prove steganography specifically, only that the file differs from a known baseline; it also requires a trusted original hash for comparison, which an investigator will not always possess in real casework.
- **Byte-level comparison** (`cmp -l`) adds forensic precision beyond a simple hash mismatch: it quantifies how much changed (1,374 bytes) and where (starting at offset 29,141), proving the BMP header was untouched and that the modification is sparse and scattered through the pixel array — a pattern consistent with LSB substitution.

## 9. Authorised Passphrase Recovery

A separate, self-generated steganographic test image (`stegseek_test.bmp`), distinct from the Task 2/4 evidence, was created specifically for this task to demonstrate authorised dictionary-based passphrase recovery without risk to the primary evidence chain. A deliberately simple, dictionary-based passphrase (`sunflower92`) was embedded, and a five-entry laboratory wordlist containing the real passphrase among four decoys was prepared.

<img width="986" height="273" alt="Fig 9 hashes differ" src="https://github.com/user-attachments/assets/f5565b36-c8e6-46db-97de-94698b407373" />

*Figure 9: Separate test image created; test payload embedded with a known, dictionary-based passphrase (`sunflower92`); original payload hash recorded.*

<img width="989" height="275" alt="Fig 10 integrity verification" src="https://github.com/user-attachments/assets/9cd222a3-5237-4cfb-b040-d97d4bbd1a85" />

*Figure 10: Laboratory wordlist (`lab_wordlist.txt`) containing the deliberately selected passphrase alongside decoy entries.*

<img width="983" height="252" alt="Fig 11 Test image" src="https://github.com/user-attachments/assets/ad8d2c7c-aae5-4e79-950c-2cb596f201ee" />

*Figure 11: StegSeek 0.6 dictionary attack against the self-generated test image, re-run with the output file removed to obtain a clean timing measurement: passphrase correctly identified in 0.15 seconds real time (0.09 seconds CPU/user time).*

| Metric | Result |
|---|---|
| Tool / version | StegSeek 0.6 |
| Target | `stegseek_test.bmp` (self-generated, isolated from primary evidence) |
| Wordlist size | 5 entries |
| Passphrase recovered | `sunflower92` (correct) |
| Original embedded filename recovered | `stegseek_test_secret.txt` |
| Execution time (uninterrupted run) | 0.15 s real / 0.09 s user (CPU) / 0.02 s sys |
| Recovered file integrity | Byte-for-byte identical to original (`diff` exit code 0); SHA-256 `cb28b03836ba7a7082966e73bbe33fab7b5868eac7d5e8af1a8134fc52ae4c68` matches on both original and recovered files |

*Table 2: StegSeek authorised passphrase recovery — summary of tools, commands, timing, results and integrity verification.*

### 9.1 Discussion: Passphrase Complexity and Wordlist Coverage

This result demonstrates that dictionary-based recovery tools such as StegSeek succeed only when the actual passphrase is present within the supplied wordlist; recovery is fundamentally a membership test, not a general cryptanalytic break. Because `sunflower92` was deliberately included among only five candidates, the attack succeeded instantly regardless of the passphrase's inherent strength — a dictionary attack's success is governed entirely by wordlist coverage, not by the computational difficulty of the passphrase itself.

Had the passphrase been absent from the wordlist, or had it been a longer, higher-entropy, non-dictionary string (for example a random 20-character key), StegSeek would have reported failure regardless of runtime, since brute-forcing the full keyspace of such a passphrase is computationally infeasible. This reveals a key limitation of StegSeek/Stegcracker-style recovery: effectiveness depends entirely on the passphrase being a predictable, dictionary-derivable string, and on the wordlist being comprehensive enough to include it. Against a strong, random, sufficiently long passphrase — the kind recommended by good security practice — these tools would fail entirely, which is itself the intended security property of Steghide's passphrase-based protection.

## 10. Investigation Findings: Independently Supplied Evidence

An independently supplied evidence image was obtained from the course materials for blind investigation, separate from the carrier image used in Tasks 1–5. Its cryptographic hash was established immediately upon download, before any further examination, per forensic best practice:

<img width="650" height="305" alt="Fig 12 wordlist" src="https://github.com/user-attachments/assets/6c36fb1d-ede2-4326-85fd-94f92077c3b5" />

*Figure 12: Independently supplied evidence image downloaded (9,277,494 bytes, BMP, 1365×2265×24) and its first 200 bytes examined to confirm a valid binary file rather than an HTML download-warning page.*

<img width="966" height="373" alt="Fig 13 stegseek " src="https://github.com/user-attachments/assets/3ebe6966-c198-45cc-9b62-2b3874d5b3ff" />

*Figure 13: Cryptographic hash of the supplied evidence image recorded (SHA-256 `6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db`, MD5 `7f77e02253d5ae6426c4d0c932325ae3`) prior to examination; original preserved read-only.*

<img width="1871" height="631" alt="Fig 14 image examination" src="https://github.com/user-attachments/assets/5b31f92d-5326-488b-8d55-ad15047aa491" />

*Figure 14: Comparative hash analysis — the supplied evidence image's SHA-256 hash is found to be identical to the known-clean carrier image used throughout Tasks 1–5.*

<img width="881" height="375" alt="Fig 15 cryptographic hash" src="https://github.com/user-attachments/assets/7bbd77e2-9411-4f0f-8c7f-f9c5e8d70bed" />

*Figure 15: Authorised passphrase recovery attempted against the supplied evidence image using StegSeek, first against the laboratory wordlist, then against the full RockYou wordlist (approximately 14 million entries, 99.81% searched); no valid passphrase was found in either attempt.*

**Finding:** the independently supplied evidence image was examined using a layered methodology combining cryptographic hash comparison and tool-based steganographic analysis. SHA-256 hash comparison against the known-clean laboratory carrier image showed an exact match, indicating no byte-level modification had occurred. Extraction attempts using Steghide (blank passphrase) and StegSeek — first against a small targeted laboratory wordlist, then against the full RockYou wordlist — uniformly failed to identify any valid passphrase or extract embedded content. These independent and corroborating lines of evidence support a confirmed negative finding: the supplied evidence image contains no concealed steganographic data.

It is noted that a sufficiently high-entropy, non-dictionary passphrase could theoretically still protect embedded data undetectable by dictionary-based methods alone; however, the exact hash match with the known-clean carrier independently and more strongly supports the conclusion of no modification at all, since any successful Steghide embedding — regardless of passphrase strength — necessarily alters pixel byte content and therefore the file's cryptographic hash. No findings in this section were fabricated or assumed; the absence of concealed content is the genuine, evidence-supported result of this investigation.

## 11. Cryptographic Integrity Verification

<img width="1083" height="350" alt="Fig 16 hshing" src="https://github.com/user-attachments/assets/177d8330-0abe-4ddf-a290-b9dddaa48535" />

*Figure 16: Task 4 integrity verification — SHA-256 of the recovered file (`5bfff5b397897c35954413e6284de39f0b31072343fe81b394fa12a9af815854`) compared against the pre-embedding original hash of `secret.txt`, confirmed identical.*

| Artefact pair | Original SHA-256 | Recovered / comparison SHA-256 |
|---|---|---|
| `secret.txt` vs `secret_recovered.txt` (Task 4) | `5bfff5b3...af815854` | `5bfff5b3...af815854` — Match |
| `stegseek_test_secret.txt` vs `stegseek_test.bmp.out` (Task 5) | `cb28b038...2ae4c68` | `cb28b038...2ae4c68` — Match |
| `supplied_evidence_image.bmp` vs `carrier.bmp` (Task 6) | `6508bebb...653c4db` | `6508bebb...653c4db` — Match (confirms no modification) |

*Table 3: Summary of all cryptographic integrity verifications performed across the investigation.*

In every case where data was recovered from a steganographic carrier (Tasks 4 and 5), the recovered file's SHA-256 hash was found identical to the hash of the original file calculated prior to embedding, confirming that extraction was performed without corruption, truncation or alteration. In Task 6, hash identity between the supplied evidence and the known-clean carrier served as the primary evidence of non-modification, independently corroborated by exhaustive dictionary-based extraction failure.

## 12. Technical Limitations

- **Chain-of-custody note (Task 3/4 file versioning):** the `stego_image.bmp` analysed structurally in Section 8 was an earlier generation of the file than the one successfully extracted from in Section 7.2, due to a shell quoting error that was identified and corrected mid-investigation (see Section 7.1). Both generations share identical structural properties, but this highlights the importance of using distinct filenames or versioned naming (e.g. `stego_image_v1.bmp`, `stego_image_v2.bmp`) when an embedding operation must be repeated, to avoid any ambiguity in evidentiary record-keeping.
- **Shell quoting with special characters:** passphrases or commands containing shell-significant characters (such as `!`, `$`, or backticks) must be enclosed in single quotes to avoid bash history expansion or unintended parsing; this was identified as a practical source of error during the investigation and is a transferable operational lesson for forensic tool use generally.
- **Dictionary-attack limitations:** StegSeek and similar tools can only recover passphrases present within the supplied wordlist. A high-entropy, non-dictionary passphrase would not be recoverable by this method regardless of execution time or wordlist size, and the RockYou wordlist, while extensive (~14 million entries), is not exhaustive of the full passphrase keyspace.
- **Metadata and visual inspection** are not reliable indicators of LSB-based steganographic concealment on photographic carrier images, as demonstrated in Section 8; reliance on these methods alone in casework could result in false negatives.
- **Hash comparison** requires a trusted original or baseline hash; in real-world casework, such a baseline is not always available, which would limit the applicability of the hash-comparison method used to confirm the Task 6 negative finding.
- **Execution timing** measured via the Unix `time` command can be misleading when a command prompts for interactive input (such as an overwrite confirmation), as the wall-clock "real" time then includes human response delay rather than genuine processing time; this was observed and corrected during Task 5 by re-running the command without an interactive prompt.

## 13. Conclusion and Recommendations

### 13.1 Conclusion

This investigation successfully reproduced, examined, and reversed a steganographic concealment scenario using Steghide and StegSeek within a controlled, isolated laboratory environment. A text file was concealed within a BMP carrier image using LSB-based substitution; comparative forensic analysis demonstrated that structural, metadata and visual inspection methods are ineffective at detecting such concealment, while cryptographic hash comparison and byte-level differencing reliably identified it. Authorised extraction, using both a known passphrase and dictionary-based passphrase recovery, successfully recovered the concealed data with full integrity, verified by matching cryptographic hashes. An independently supplied evidence image was examined using the same methodology and conclusively determined, through hash comparison and exhaustive dictionary-based extraction attempts, to contain no concealed data. All findings are supported by verifiable command output, cryptographic hash values and screenshot evidence, in accordance with the academic integrity and evidentiary standards required of this investigation.

### 13.2 Recommendations

- Use cryptographic hash comparison, not metadata or visual inspection, as the primary screening method for suspected LSB-based steganographic concealment.
- Maintain a trusted baseline hash of carrier/original files wherever possible, to enable future integrity and concealment checks.
- Use versioned or uniquely timestamped filenames for any evidence artefact that is regenerated during an investigation, to preserve an unambiguous chain of custody.
- Recognise dictionary-based passphrase recovery (StegSeek/Stegcracker) as effective only against predictable, dictionary-derivable passphrases; recommend strong, random, non-dictionary passphrases as a practical countermeasure against this class of recovery technique.
- Always enclose passphrases or arguments containing shell-significant characters in single quotes to prevent unintended shell interpretation.
- Where steganographic concealment is suspected but not confirmed by hash comparison (e.g. no baseline available), supplement dictionary-based recovery with statistical steganalysis techniques (not covered in this investigation) for stronger assurance.

## 14. References

- Hetzl, S. Steghide — Official documentation and source, https://steghide.sourceforge.net/
- de Jager, R. StegSeek — A lightning-fast steghide cracker, https://github.com/RickdeJager/StegSeek
- ICDFA. CIP-B102 Lab 06: Steganographic Data Concealment, Detection and Recovery — Lab brief and task instructions.
- ICDFA. CIP-B102 Lecture 10: Steganography (course presentation).

## 15. Appendices and Supporting Evidence

The following supporting artefacts accompany the submitted report, per the submission requirements:

| Artefact | Description |
|---|---|
| `_tower_original_image_for_lab.bmp` | Original, unmodified course-supplied carrier image (evidence/, read-only) |
| `supplied_evidence_image.bmp` | Independently supplied evidence image for Task 6 (evidence/, read-only) |
| `secret.txt` / `secret_recovered.txt` | Original and recovered confidential text file (Task 2/4) |
| `stegseek_test_secret.txt` / `stegseek_test.bmp.out` | Original and recovered test payload (Task 5) |
| `stego_image.bmp` / `stegseek_test.bmp` | Steganographic images generated during the investigation |
| `reports/*.txt` | All recorded SHA-256 and MD5 hash values |
| `screenshots/` | All 16 figures referenced in this report, as captured during the investigation |

*Table 4: Index of supporting evidence submitted alongside this report.*

## 16. Repository structure

```text
CIP-B102-Lab06_Beatrice_Nduta/
├── README.md                                             # this report (Markdown)
├── CIP-B102_Lab06_Beatrice_Nduta_Steganography_Report.pdf # official PDF report (16 sections)
└── screenshots/                                          # Figures 1 to 16
    ├── fig01_workdir_and_download.png
    ├── fig02_carrier_details_and_hashes.png
    └── ...
```

> Evidence image files (BMP carriers, embedded/recovered text payloads) are not included; all findings are fully supported by the command output and hash values documented above.
