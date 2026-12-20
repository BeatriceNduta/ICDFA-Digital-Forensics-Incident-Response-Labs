# CIP-B102 Lab 06: Steganographic Data Concealment, Detection and Recovery

**Student:** Beatrice Nduta (C11/26/PCDFIR/17016)
**Course:** CIP-B102 Foundations of Computer and Digital Forensics (ICDFA)
**Date of work:** 20 December 2026
**Environment:** Kali Linux VM; Steghide 0.6.0; StegSeek 0.6; exiftool 13.55

> Educational lab work in an isolated, authorised environment. Evidence files (`.bmp` images, text payloads) are not included — they are either course-supplied or self-generated and are not required to verify the findings below, which are fully supported by command output and cryptographic hashes.

---

## Contents

1. [Objective](#1-objective)
2. [Scope and authority](#2-scope-and-authority)
3. [Environment and evidence](#3-environment-and-evidence)
4. [Task 1: Preparation and evidence preservation](#4-task-1-preparation-and-evidence-preservation)
5. [Task 2: Steganographic concealment](#5-task-2-steganographic-concealment)
6. [Task 3: Forensic examination and comparative analysis](#6-task-3-forensic-examination-and-comparative-analysis)
7. [Task 4: Hidden data extraction and integrity verification](#7-task-4-hidden-data-extraction-and-integrity-verification)
8. [Task 5: Authorised passphrase recovery](#8-task-5-authorised-passphrase-recovery)
9. [Task 6: Supplied evidence investigation](#9-task-6-supplied-evidence-investigation)
10. [Procedural issue and correction](#10-procedural-issue-and-correction)
11. [Limitations](#11-limitations)
12. [Conclusion](#12-conclusion)
13. [Repository structure](#13-repository-structure)

---

## 1. Objective

Reproduce a suspected steganographic concealment technique in a controlled lab environment: embed a text payload within a BMP carrier image using Steghide, examine and compare the original and modified images, extract the concealed data with a known passphrase, perform authorised dictionary-based passphrase recovery with StegSeek, and independently investigate a separately supplied evidence image — all while preserving evidence integrity and documenting every step with verifiable command output and cryptographic hashes.

## 2. Scope and authority

All work was performed on course-supplied or self-generated files within an isolated Kali Linux VM. No third-party systems, networks, or data were accessed. StegSeek (a dictionary-based Steghide passphrase cracker) was used only against self-generated test evidence and the course-supplied evidence image — never against anything outside this authorised lab scope.

## 3. Environment and evidence

| Field | Details |
|---|---|
| Case folder | `~/CIP-B102-Lab06_Beatrice_Nduta/{evidence,working,recovered,reports,screenshots}` |
| Carrier image | `_tower_original_image_for_lab.bmp` — BMP, 1365×2265×24, 9,277,494 bytes |
| Carrier SHA-256 | `6508bebb94bd8ec0833b9f85580cda4261d89632ddc89e7f9f7093b5e653c4db` |
| Carrier MD5 | `7f77e02253d5ae6426c4d0c932325ae3` |

## 4. Task 1: Preparation and evidence preservation

A dedicated case directory was created to separate original evidence from working copies, recovered artefacts and reports. The carrier image was downloaded, its name/size/type/hash recorded before any handling, then locked read-only — all further work was performed on a writable copy.

```bash
mkdir -p ~/CIP-B102-Lab06_Beatrice_Nduta/{evidence,working,recovered,reports,screenshots}
cd ~/CIP-B102-Lab06_Beatrice_Nduta/evidence
wget -q https://raw.githubusercontent.com/frankwxu/digital-forensics-lab/main/Basic_Computer_Skills_for_Forensics/steganography/_tower_original_image_for_lab.bmp

sha256sum _tower_original_image_for_lab.bmp | tee ../reports/original_carrier_sha256.txt
md5sum _tower_original_image_for_lab.bmp | tee ../reports/original_carrier_md5.txt
stat _tower_original_image_for_lab.bmp

chmod a-w _tower_original_image_for_lab.bmp
cp _tower_original_image_for_lab.bmp ../working/carrier.bmp
cd ../working && chmod u+w carrier.bmp
```

<img width="1349" height="359" alt="Fig 1 working dir and image download" src="https://github.com/user-attachments/assets/523d251f-a7f3-46dc-bb3e-e6bdcdf8487f" />

*Figure 1: Case folder created and course-supplied carrier image downloaded.*

<img width="870" height="387" alt="Fig 2 image details" src="https://github.com/user-attachments/assets/25d30b4d-e0d9-4fb6-b40c-ef533b77668f" />

*Figure 2: Carrier image details recorded — file name, size, BMP type, SHA-256 and MD5 hashes, and full `stat` metadata.*

<img width="748" height="386" alt="Fig 3 image permissions" src="https://github.com/user-attachments/assets/4eddc6a7-3acf-448a-a348-dc6d40bfc99a" />

*Figure 3: Original evidence set to read-only (`chmod a-w`); working copy created and write access deliberately restored on the copy only (`chmod u+w`).*

**What this step means:** every file's data lives on disk in numbered blocks; preserving the original read-only and working only on a hashed copy means any later analysis can be proven not to have altered the evidence.

## 5. Task 2: Steganographic concealment

A text file containing identifying details was created and hashed, then embedded into a copy of the carrier using Steghide, protected by a passphrase, saved as a separate file so the original carrier was never modified.

```bash
cat > ../evidence/secret.txt << 'EOF'
Full Name: Beatrice Nduta
Registration Number: C11/26/PCDFIR/17016
Laboratory Reference: CIP-B102-Lab06-Beatrice_Nduta-2026-12-20
EOF
sha256sum ../evidence/secret.txt | tee ../reports/secret_original_sha256.txt

cp carrier.bmp stego_image.bmp
steghide embed -cf stego_image.bmp -ef ../evidence/secret.txt -p 'CIPB102Lab06!'
```

<img width="912" height="364" alt="Fig 4 text file and hashing" src="https://github.com/user-attachments/assets/bfcb5a59-225e-4717-b2b3-625ea29a1577" />

*Figure 4: Confidential text file created with identifying details; original SHA-256 hash recorded (`5bfff5b3...af815854`).*

<img width="772" height="365" alt="Fig 5 Steghide for file embeding" src="https://github.com/user-attachments/assets/75c1c543-43dc-4189-9c80-c93130c4e3a6" />

*Figure 5: Steghide embedding command and result. (The shell quoting issue visible here is explained in [Section 10](#10-procedural-issue-and-correction).)*

**What this step means:** LSB (Least Significant Bit) substitution hides data by replacing the lowest-order bit of pixel colour values with bits of the payload — a change of at most 1 out of 256 per colour channel, invisible to the eye. Steghide additionally encrypts the payload and scatters it pseudo-randomly across pixel data rather than sequentially, defeating naive detection.

## 6. Task 3: Forensic examination and comparative analysis

> **Note on evidence version:** this comparison was performed against the initial `stego_image.bmp` (SHA-256 `99eefdaa...940d95e`), generated before the passphrase-quoting correction described in [Section 10](#10-procedural-issue-and-correction). All structural properties discussed (size, BMP header, metadata) are identical between this version and the corrected version used in Task 4, since both were produced by the same Steghide embedding process against the same carrier; only the passphrase and resulting pixel content differ between the two generations.

```bash
file carrier.bmp stego_image.bmp
xxd carrier.bmp | head -3; xxd stego_image.bmp | head -3
exiftool carrier.bmp; exiftool stego_image.bmp
sha256sum carrier.bmp stego_image.bmp
cmp -l carrier.bmp stego_image.bmp | wc -l
cmp carrier.bmp stego_image.bmp
display carrier.bmp & ; display stego_image.bmp &
```

<img width="1049" height="359" alt="Fig 6 File comparison" src="https://github.com/user-attachments/assets/56e8ccfd-0868-43f3-ba14-552eb1de8094" />

*Figure 6: File sizes, `file` output and BMP header bytes (`xxd`) are identical between carrier and stego image.*

<img width="746" height="828" alt="Fig 8 metadata" src="https://github.com/user-attachments/assets/78fae5ee-8526-40c4-b5c7-9637512ce62d" />

*Figure 7: Every structural metadata field (dimensions, bit depth, compression, resolution, colour settings) is identical; only file-system Modified/Change timestamps differ.*

<img width="986" height="273" alt="Fig 9 hashes differ" src="https://github.com/user-attachments/assets/df15f752-4cac-45c4-a7ff-a4393ce75bea" />

*Figure 8: SHA-256 hashes are completely different. `cmp -l` shows only 1,374 of 9,277,494 bytes (~0.015%) differ, with the first difference at offset 29,141 — well past the 54-byte BMP header.*

**Identified anomalies:** none observable through file size, metadata, structural header inspection, or visual inspection. The only detectable anomaly across all methods was the cryptographic hash mismatch.

**Discussion — effectiveness and limitations of each detection method:**

- **Metadata analysis** is **ineffective**: every structural/descriptive field matched exactly, and Steghide deliberately avoids touching header-level metadata.
- **Visual inspection** is **ineffective** for a complex photographic carrier: the eye cannot detect single-bit changes scattered across ~0.015% of pixel bytes.
- **Cryptographic hash comparison** is the **only fully reliable method** demonstrated: a single changed bit produces a completely different hash (the avalanche effect), but it requires a trusted baseline hash, which real casework won't always have.
- **Byte-level comparison** (`cmp -l`) adds precision beyond a hash mismatch: it quantifies how much changed and confirms the header was untouched, consistent with LSB substitution.

## 7. Task 4: Hidden data extraction and integrity verification

The (corrected) `stego_image.bmp` was examined and the concealed file extracted using the known passphrase.

```bash
steghide extract -sf stego_image.bmp -p 'CIPB102Lab06!' -xf ../recovered/secret_recovered.txt
diff ../evidence/secret.txt ../recovered/secret_recovered.txt
echo "Exit code: $?"
sha256sum ../recovered/secret_recovered.txt | tee ../reports/secret_recovered_sha256.txt
```

<img width="989" height="275" alt="Fig 10 integrity verification" src="https://github.com/user-attachments/assets/2eb029de-d9a2-45fe-ab32-c30823835af8" />

*Figure 9: SHA-256 of the recovered file matches the pre-embedding original exactly (`5bfff5b3...af815854`); `diff` returned no differences (exit code 0).*

**What this step means:** a matching hash before and after extraction proves the recovered file is byte-for-byte identical to what was embedded — no corruption, truncation, or alteration occurred.

## 8. Task 5: Authorised passphrase recovery

A separate, self-generated test image (kept distinct from the primary evidence) was created with a deliberately weak, dictionary-based passphrase, to demonstrate recovery with StegSeek against a small wordlist.

```bash
cp carrier.bmp stegseek_test.bmp
echo "Test payload for Stegseek passphrase recovery demonstration." > ../evidence/stegseek_test_secret.txt
sha256sum ../evidence/stegseek_test_secret.txt | tee ../reports/stegseek_test_secret_original_sha256.txt
steghide embed -cf stegseek_test.bmp -ef ../evidence/stegseek_test_secret.txt -p 'sunflower92'

# lab_wordlist.txt: 5 entries including the real passphrase among 4 decoys
stegseek stegseek_test.bmp ../working/wordlists/lab_wordlist.txt
```

<img width="983" height="252" alt="Fig 11 Test image" src="https://github.com/user-attachments/assets/64e78afa-18e3-4566-b618-9b1d1a802f75" />

*Figure 10: Separate test image created; test payload embedded with a known, dictionary-based passphrase (`sunflower92`).*

<img width="650" height="305" alt="Fig 12 wordlist" src="https://github.com/user-attachments/assets/b5a930db-8640-4b11-9baf-41239e919696" />

*Figure 11: Five-entry wordlist containing the deliberately selected passphrase among decoys.*

<img width="966" height="373" alt="Fig 13 stegseek " src="https://github.com/user-attachments/assets/7e6572d6-ce20-4e41-bf6d-b17585600e1d" />

*Figure 12: StegSeek correctly identifies the passphrase, recovers the original filename, and extracts the payload in 0.15s real time (0.09s CPU) — verified byte-for-byte identical via `diff` and matching SHA-256.*

| Metric | Result |
|---|---|
| Tool / version | StegSeek 0.6 |
| Wordlist size | 5 entries |
| Passphrase recovered | `sunflower92` (correct) |
| Execution time (clean run) | 0.15s real / 0.09s user (CPU) |
| Recovered file integrity | SHA-256 `cb28b038...2ae4c68` matches original exactly |

**Discussion — passphrase complexity and wordlist coverage:** dictionary-based recovery is a membership test, not a cryptanalytic break — success depends entirely on wordlist coverage, not passphrase strength. A short dictionary word is recovered instantly regardless of runtime; a long, random, non-dictionary passphrase would defeat this method entirely, which is the intended security property of Steghide's design.

## 9. Task 6: Supplied evidence investigation

An independently supplied evidence image was hashed immediately upon download, before any further handling, then examined.

```bash
wget --no-check-certificate '<drive link>' -O supplied_evidence_image.bmp
head -c 200 supplied_evidence_image.bmp    # confirm real binary, not an HTML warning page

sha256sum supplied_evidence_image.bmp | tee ../reports/supplied_evidence_sha256.txt
md5sum supplied_evidence_image.bmp | tee ../reports/supplied_evidence_md5.txt
chmod a-w supplied_evidence_image.bmp

# Compare against the known-clean carrier
sha256sum supplied_evidence_image.bmp ~/CIP-B102-Lab06_Beatrice_Nduta/working/carrier.bmp

# Attempt extraction / recovery
steghide info supplied_evidence_image.bmp
stegseek supplied_evidence_image.bmp ../working/wordlists/lab_wordlist.txt
sudo gunzip -k /usr/share/wordlists/rockyou.txt.gz
stegseek supplied_evidence_image.bmp /usr/share/wordlists/rockyou.txt
```

![Uploading Fig 14 image examination.png…]()

*Figure 13: Independently supplied evidence image downloaded (9,277,494 bytes, BMP, 1365×2265×24) and its first 200 bytes checked to confirm a valid binary file rather than an HTML download-warning page.*

<img width="881" height="375" alt="Fig 15 cryptographic hash" src="https://github.com/user-attachments/assets/1738de07-bd6a-4e2c-b95e-ea93cb953a42" />

*Figure 14: Cryptographic hash of the supplied evidence image recorded before examination; original preserved read-only.*

![Uploading Fig 16 hshing.png…]()

*Figure 15: The supplied evidence image's SHA-256 hash is found to be identical to the known-clean carrier used throughout Tasks 1–5.*

![Uploading Fig 17 Cracker password.png…]()

*Figure 16: Passphrase recovery attempted against the supplied evidence image using StegSeek, first against the lab wordlist, then against the full RockYou wordlist (~14 million entries, 99.81% searched); no valid passphrase found in either attempt.*

**Finding:** the supplied evidence image's SHA-256 hash is identical to the known-clean carrier, and Steghide (blank passphrase) and StegSeek (small wordlist, then RockYou) all failed to extract anything. These independent, corroborating lines of evidence support a **confirmed negative finding**: the supplied evidence image contains no concealed steganographic data. The exact hash match is the strongest evidence, since any successful embedding — regardless of passphrase strength — necessarily changes pixel bytes and therefore the hash.

## 10. Procedural issue and correction

During Task 2, embedding the passphrase in double quotes (`"CIPB102Lab06!"`) triggered bash history expansion on the `!` character, producing an incomplete shell parse (visible as a `dquote>` continuation prompt). Steghide reported success, but the embedded passphrase did not match what was intended, and the first extraction attempt failed.

**Fix:** the file was regenerated from a fresh copy of `carrier.bmp`, re-embedding with the passphrase in **single quotes** (`'CIPB102Lab06!'`), which are not subject to bash history expansion. The corrected file's SHA-256 (`3990b427...35b9dd8`) is the one successfully used for extraction in Task 4.

```bash
# Avoid this:
steghide embed -cf stego_image.bmp -ef secret.txt -p "CIPB102Lab06!"   # ! triggers history expansion in double quotes

# Use this instead:
steghide embed -cf stego_image.bmp -ef secret.txt -p 'CIPB102Lab06!'   # single quotes are safe
```

## 11. Limitations

- **Chain-of-custody note:** the `stego_image.bmp` structurally analysed in Task 3 was an earlier generation than the one successfully extracted from in Task 4 (see Section 10). Both share identical structural properties, but this highlights the value of versioned filenames (e.g. `stego_image_v1.bmp`) when an embedding step must be repeated.
- **Dictionary-attack limitation:** StegSeek can only recover passphrases present in the supplied wordlist; a high-entropy random passphrase would not be recoverable regardless of runtime or wordlist size.
- **Metadata/visual inspection** are not reliable indicators of LSB-based concealment on photographic carriers.
- **Hash comparison** requires a trusted baseline hash, which is not always available in real casework.
- **Timing caveat:** the Unix `time` command can be misleading when a command prompts for interactive input — the first StegSeek timing run included human response delay in its "real" time; a clean re-run without the prompt gave an accurate 0.15s.

## 12. Conclusion

Cryptographic hash comparison, not metadata or visual inspection, reliably detects LSB-based steganographic concealment. Authorised dictionary-based passphrase recovery is effective only against predictable, dictionary-derivable passphrases and sufficient wordlist coverage, not against passphrase strength in general. The independently supplied evidence image was conclusively shown, through hash comparison and exhaustive dictionary attack, to contain no concealed data.

## 13. Repository structure

```text
CIP-B102-Lab06_Beatrice_Nduta/
├── README.md                              # this report
├── CIP-B102_Lab06_Report_2page.pdf        # 2-page summary report
└── screenshots/                           # Figures 1 to 16
    ├── fig01_workdir_and_download.png
    ├── fig02_carrier_details_and_hashes.png
    └── ...
```

> Evidence image files (BMP carriers, embedded/recovered text payloads) are not included; all findings are fully supported by the command output and hash values documented above.
