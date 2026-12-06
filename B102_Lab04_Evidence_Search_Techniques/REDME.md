# B102 Lab04: Evidence Search Techniques (Metadata)



| Field | Details |

| :--- | :--- |

| **Institution** | International Cybersecurity and Digital Forensics Academy (ICDFA) |

| **Course** | CIP-B102 - Lab04 Evidence Search Techniques (Metadata) |

| **Examiner** | Beatrice Nduta |

| **Environment** | Kali Linux (`kali@kali`) |

| **Acquired Evidence Image** | `Lab04_USB-Image.NTFS.001` |

| **MD5 Baseline Hash** | `fa7eecd50a691ab3245653ae91b762b2` |

| **Working Directory** | `~/CIP-B102-Lab04_Beatrice_Nduta/` |



---



## Executive Summary



This report documents a digital forensics investigation of an acquired NTFS USB disk image (`Lab04_USB-Image.NTFS.001`) focusing on metadata-based evidence search techniques. Using Linux command-line utilities, the examination covers forensic workspace isolation, cryptographic hashing, read-only loop mounting, recursive traversal, pattern matching via wildcards and regular expressions, permission analysis, and MACB (Modify, Access, Change, Birth) timestamp behavior. Finally, controlled timestomping experiments illustrate how file timestamps can be forged and why timeline evidence requires independent corroboration.



---



## Investigation Walkthrough Summary



| Phase & Step | Key Commands Executed | Forensic Purpose & Findings |

| :--- | :--- | :--- |

| **Steps 1–3:** Workspace, Acquisition & Hashing | `mkdir -p ~/CIP-B102-Lab04_Beatrice_Nduta/{searchlab,reports,screenshots}`<br>`wget -q <source_url>/NTFS.001`<br>`md5sum NTFS.001` | Isolated case artifacts and computed baseline MD5 hash (`fa7eecd50a691ab3245653ae91b762b2`) to verify evidence integrity before and after analysis. |

| **Steps 4–5:** Image Inspection & Read-Only Mount | `file NTFS.001`<br>`sudo losetup --partscan --find --show --read-only NTFS.001` | Identified DOS/MBR boot sector with an NTFS partition (`ID=0x7`, sector 128). Attached to `/dev/loop0` in read-only mode to prevent metadata alteration. |

| **Steps 6–7:** Directory Structure & Enumeration | `tree /run/media/kali/"NEW VOLUME"`<br>`cd /run/media/kali/"NEW VOLUME" && find .` | Mapped 3 directories and 14 files, including the `forTeaching` directory containing documents, hashes, a PST archive, and Python scripts. |

| **Step 8:** Name, Wildcard & Regex Searches | `find . -iname hash.TXT`<br>`find . -type f -name "*123*"`<br>`find . -type f -regextype egrep -regex ".*[A-Z]{3}.*\..*"` | Demonstrated case-insensitive matching (`-iname`), glob wildcards (`*`, `?`), and extended regex filters to locate filenames containing digits or uppercase sequences. |

| **Step 9:** Mounted Volume Permissions | `find ./forTeaching -type f -perm 777 -print`<br>`ls -l ./forTeaching` | Returned no `777` matches; all files displayed uniform `755` permissions assigned by Linux at mount time rather than native Windows ACLs. |

| **Steps 10–13:** MACB Behavior, Time, Size & User Filters | `stat myFile.txt`<br>`sudo chmod 664 testTimeStamp.txt`<br>`find . -type f -cmin -60`<br>`find . -size +10M -size -300M`<br>`find /home -user kali -iname "*.txt"` | Verified that content edits update both `mtime` and `ctime`, whereas `chmod` updates only `ctime` and editor reads update `atime`. Filtered artifacts by time windows, byte/MB sizes, and user ownership. |

| **Step 14:** Timestomping & Anti-Forensics | `sudo timedatectl set-ntp false`<br>`sudo date --set "2023-01-01 01:01:01"`<br>`touch -a -m -t 203501231145.20 fakeTime2.txt`<br>`touch fakeTime3.txt -r fakeTime2.txt`<br>`history \| tail` | Backdated file birth via clock manipulation after disabling NTP/VMware sync, forged future timestamps via `touch`, and uncovered tampering commands in bash history. |



---



## Key Technical Findings & Metadata Mechanics



> **Windows File System Permissions on Linux:** Querying `-perm 777` on `./forTeaching` yielded zero files while `ls -l` showed every file set to `-rwxr-xr-x` (755). Because NTFS is a Windows file system, Linux applies uniform mount-time default permissions rather than storing POSIX bits; consequently, mounted permission flags are not valid forensic evidence of original Windows file permissions.



| Action Performed | `atime` (Access) | `mtime` (Modify) | `ctime` (Change) | `Birth` (Created) |

| :--- | :--- | :--- | :--- | :--- |

| **Appending content (`>>`)** | Unchanged | **Updated** | **Updated** | Unchanged |

| **Changing permissions (`chmod 664`)** | Unchanged | Unchanged | **Updated** | Unchanged |

| **Opening file in editor (`l3afpad`)** | **Updated** | Unchanged | Unchanged | Unchanged |

| **Copying recursively (`cp -r`)** | New (copy time) | New (copy time) | New (copy time) | New (copy time) |

| **Archive copying (`cp -a`)** | Preserved | Preserved | New (copy time) | New (copy time) |



---



## Why Timestamps Require Independent Corroboration



* **Susceptibility to Manipulation & Distortion:** Timestamps can be deliberately forged using utilities like `touch`, skewed by inaccurate system clocks or time zone offsets, or altered by mount options such as `relatime`.

* **File Copying Artifacts:** As shown above, both `cp -r` and `cp -a` overwrite `Change` and `Birth` timestamps on copied destinations. Examiners must always establish timelines from the original read-only evidence image rather than working copies.

* **Automated Anomaly Detection:** Forged timestamps often exhibit internal inconsistencies, including `Modify` times preceding `Birth` times, `Change` times lagging behind `Modify` times, zeroed-out sub-second values (e.g., `.000000000` from `touch -t`), and discrepancies between NTFS `$STANDARD_INFORMATION` and `$FILE_NAME` attributes.

* **Corroboration & Machine Learning Limitations:** Timeline conclusions must be corroborated against independent artifacts such as system/event logs (`/var/log/auth.log`, Windows Event Logs), shell histories (`history`), browser histories, cloud sync records, and embedded file metadata. While machine learning anomaly detectors can assist in flagging forged metadata, they produce probabilistic indicators that can be evaded and cannot replace independent forensic corroboration.
