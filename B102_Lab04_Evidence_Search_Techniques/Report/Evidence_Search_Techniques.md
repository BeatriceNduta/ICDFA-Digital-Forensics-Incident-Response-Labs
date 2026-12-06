# B102 Lab04: Evidence Search Techniques (Metadata)



| Field | Details |

| :--- | :--- |

| **Institution** | International Cybersecurity and Digital Forensics Academy (ICDFA) |

| **Course** | CIP-B102 - Lab04 Evidence Search Techniques (Metadata) |

| **Examiner** | Beatrice Nduta |

| **Environment** | Kali Linux (`kali@kali`) |

| **Acquired Evidence Image** | `Lab04_USB-Image.NTFS.001` |

| **Working Directory** | `~/CIP-B102-Lab04_Beatrice_Nduta/` |



---



## Executive Summary



This report documents a digital forensics lab walkthrough focused on evidence search techniques using file metadata. Using an acquired NTFS disk image (`Lab04_USB-Image.NTFS.001`), the investigation explores directory traversal, pattern matching (wildcards and regular expressions), file permissions, and MACB (Modify, Access, Change, Birth) timestamp behavior. Additionally, this lab demonstrates how timestamps can be manipulated (timestomping) and outlines forensic methodologies for detecting anomalies and corroborating timeline evidence.



---



## Investigation Walkthrough



### Step 1: Creating the Working Directory

To maintain proper case organization and prevent cross-contamination of evidence, a dedicated directory structure was created for the investigation.



```bash

mkdir -p ~/CIP-B102-Lab04_Beatrice_Nduta/{searchlab,reports,screenshots}

cd ~/CIP-B102-Lab04_Beatrice_Nduta/searchlab

```

![Fig 1: Working directory setup](screenshots/fig1_working_dir.png)



---



### Step 2: Evidence File Acquisition

Acquiring the exact target evidence file while preserving its integrity is critical. The evidence image was downloaded into the isolated `searchlab` directory for subsequent read-only analysis.



```bash

wget -q https://www.dropbox.com/<redacted_path>/NTFS.001

ls -l

```

![Fig 2: Evidence file acquisition](screenshots/fig2_evidence_acquisition.png)



---



### Step 3: File Verification and Hashing

Generating a cryptographic hash immediately upon acquisition establishes a baseline for evidence integrity. Comparing this hash before and after analysis proves that the evidence was not altered or tampered with during the examination.



```bash

md5sum NTFS.001

```

* **MD5 Hash:** `fa7eecd50a691ab3245653ae91b762b2`



![Fig 3: Original file hashing](screenshots/fig3_file_hashing.png)



---



### Step 4: Inspecting Image Information

Before mounting the image, the `file` utility was used to examine the file header and partition structure of `NTFS.001`.



```bash

file NTFS.001

```

* **Observation:** The output confirms the image contains a DOS/MBR boot sector with a single NTFS partition (`ID=0x7`) starting at sector 128.



![Fig 4: File information](screenshots/fig4_file_info.png)



---



### Step 5: Mounting the Image as Read-Only

To examine the file system without modifying any underlying metadata or timestamps, the image was attached to a loop device in read-only mode.



```bash

sudo losetup --partscan --find --show --read-only NTFS.001

```

* **Output:** `/dev/loop0` (automatically mounted to `/run/media/kali/NEW VOLUME`).



![Fig 5: Read-only loop device mount](screenshots/fig5_readonly_mount.png)



---



### Step 6: Viewing the Directory Structure

The `tree` command was executed on the mounted volume to map out the directory hierarchy and identify files of interest.



```bash

tree /run/media/kali/"NEW VOLUME"

```

![Fig 6: Directory tree view](screenshots/fig6_tree_view.png)



---



### Step 7: Recursive File Enumeration

Navigating into the mounted volume, the `find` command was used to recursively list all files and subdirectories starting from the current working directory.



```bash

cd /run/media/kali/"NEW VOLUME"

find .

```

![Fig 7: Recursive file listing](screenshots/fig7_recursive_find.png)



---



### Step 8: Name-Based Searching and Pattern Matching

To locate specific artifacts, `find` was paired with case-sensitive (`-name`), case-insensitive (`-iname`), wildcard, and extended regular expression (`-regextype egrep`) filters.



**Case-Sensitivity Testing:**

```bash

find ./forTeaching -name hash.txt

find . -name hash.TXT      # Returns no results due to case sensitivity

find . -iname hash.TXT     # Matches ./forTeaching/hash.txt

```

![Fig 8: Case-sensitive vs. case-insensitive search](screenshots/fig8_name_search.png)



**Wildcard Matching:**

```bash

find . -type f -name "h*"

find . -type f -name "h??h*"

find . -type f -name "*123*"

```

![Fig 9: Wildcard pattern matching](screenshots/fig9_wildcard_search.png)



**Regular Expression (Regex) Matching:**

```bash

find . -type f -regextype egrep -regex ".*[0-9]+\..*"

find . -type f -regextype egrep -regex ".*[A-Z]{3}.*\..*"

```

![Fig 10: Regular expression search](screenshots/fig10_regex_search.png)



---



### Step 9: Analyzing File Permissions on Mounted Windows Volumes

The `find` command was used to query files with specific permission bits (e.g., `777`), followed by `ls -l` to inspect actual permissions on the `forTeaching` directory.



```bash

find ./forTeaching -type f -perm 777 -print

ls -l ./forTeaching

```

![Fig 11: File permission inspection](screenshots/fig11_permissions_view.png)



> **Forensic Note:** `find -perm 777` returned no results. All files in `forTeaching` display uniform `755` (`-rwxr-xr-x`) permissions because `NTFS.001` is a Windows-based file system mounted on Linux. Linux assigns uniform default permissions at mount time rather than reading native Unix permission bits. Therefore, these permission attributes do not reflect how the files were originally configured on the source Windows system.



---



### Step 10: Timestamp Behavior (`mtime` vs. `ctime`)

To observe how Linux tracks file modifications versus metadata changes, test files (`myFile.txt` and `testTimeStamp.txt`) were created and altered in the working directory.



```bash

cd ~/CIP-B102-Lab04_Beatrice_Nduta/searchlab

echo "hello world" > myFile.txt

echo "hello world again!" >> myFile.txt

stat myFile.txt

```

![Fig 12: Modifying content updates both mtime and ctime](screenshots/fig12_mtime_ctime.png)



Next, permissions were modified using `chmod` to test whether metadata updates alter the content modification time (`mtime`):



```bash

echo "test for deletion" > testTimeStamp.txt

sudo chmod 664 testTimeStamp.txt

stat testTimeStamp.txt

```

![Fig 13: Permission changes update ctime without affecting mtime](screenshots/fig13_chmod_ctime.png)



Finally, opening the file in a text editor (`l3afpad`) updated the access time (`atime`) without modifying `mtime` or `ctime`:



```bash

l3afpad testTimeStamp.txt

```

![Fig 14: Reading a file updates atime](screenshots/fig14_leafpad_access.png)



* **Key Takeaway:** Modifying file content (`mtime`) automatically updates the status change time (`ctime`). However, altering metadata such as permissions (`chmod`) updates `ctime` *without* changing `mtime`.



---



### Step 11: Searching by File Permissions

Using numeric and symbolic permission flags, `find` was used to locate files matching exact or partial read/write permissions in the local workspace.



```bash

find . -type f -perm 664

find . -type f -perm 644

find . -type f -perm /u=r

find . -type f -perm /u=w

```

![Fig 15: Searching files by permission flags](screenshots/fig15_perm_search.png)



---



### Step 12: Searching by Time and File Size

Time-based (`-cmin`, `-amin`, `-atime`) and size-based (`-size`) filters allow examiners to narrow down recent activity or locate specific file types (such as disk images or logs). Note that time qualifiers use `-n` (less than `n`), `+n` (greater than `n`), and `n` (exact).



```bash

find . -type f -cmin -60

find . -type f -amin -60

sudo find / -type f -atime -1 | grep "test"

```

![Fig 16: Searching files changed or accessed within specific timeframes](screenshots/fig16_time_search.png)



```bash

find . -size +10M -size -300M

find . -size +20c -size -40c

```

![Fig 17: Filtering search results by file size](screenshots/fig17_size_search.png)



---



### Step 13: Searching by File Ownership

In multi-user environments, filtering by user ownership isolates artifacts belonging to a specific account.



```bash

find /home -user kali -iname "*.txt"

```

![Fig 18: Searching for files owned by user kali](screenshots/fig18_user_search.png)



---



### Step 14: Timestamp Manipulation (Timestomping) and Anti-Forensics

To demonstrate why examiners cannot rely solely on file timestamps, system clock manipulation and `touch` timestomping were tested.



1. **System Clock Manipulation:** Initially, setting the date with `sudo date --set` reverted quickly due to active NTP and VMware host time synchronization. Disabling both services allowed backdating a newly created file (`fakeTime2.txt`) to `2023-01-01`:

   ```bash

   sudo timedatectl set-ntp false

   vmware-toolbox-cmd timesync disable

   sudo date --set "2023-01-01 01:01:01"

   touch fakeTime2.txt

   stat fakeTime2.txt

   ```

   ![Fig 19: Initial system date change attempt](screenshots/fig19_date_attempt.png)

   ![Fig 20: Disabling NTP/VMware sync to backdate timestamps](screenshots/fig20_ntp_disable.png)



2. **Direct Timestomping via `touch`:** After restoring the accurate system clock, `touch` was used to forge future timestamps (`2035-01-23`) on `fakeTime2.txt` and copy those forged timestamps onto `fakeTime3.txt`:

   ```bash

   touch -a -m -t 203501231145.20 fakeTime2.txt

   touch fakeTime3.txt -r fakeTime2.txt

   stat fakeTime3.txt

   ```

   ![Fig 21: Forging timestamps using touch](screenshots/fig21_touch_timestomp.png)



3. **Command History Artifacts (Anti-Anti-Forensics):** Checking `history | tail` revealed that the bash history recorded the exact timestomping commands executed by the user, providing an independent artifact of tampering.

   ```bash

   history | tail

   ```

   ![Fig 22: Bash history revealing timestomping commands](screenshots/fig22_history_artifacts.png)



---



## Forensic Analysis: Why Timestamps Require Corroboration



Timestamps alone are fragile and should never be treated as standalone proof of when an event occurred:



* **Vulnerability to Manipulation & Distortion:** Timestamps can be intentionally forged using utilities like `touch`, skewed by incorrect system clocks or time zone mismatches, or distorted by mount options (such as `relatime`).

* **Impact of File Copying (`cp -r` vs. `cp -a`):** Copying files alters their timeline metadata. Before copying, source files retain their original `mtime`. Running `cp -r` assigns new `Modify`, `Change`, and `Birth` timestamps (reflecting the time of the copy) to all destination files. Running `cp -a` preserves the original `Modify` and `Access` times, but `Change` and `Birth` are still updated to the copy time. Therefore, forensic timelines must always be extracted from the original evidence image rather than a copied working folder.

* **Detecting Forged Timestamps:** Examiners can identify timestomping by checking for internal inconsistencies, including:

  * `Modify` timestamps occurring earlier than `Birth` timestamps.

  * `Change` timestamps lagging behind `Modify` timestamps.

  * Unusually round or zeroed-out sub-second nanosecond values (e.g., `.000000000`, as seen in Fig 21 after running `touch -t`).

  * Mismatches between NTFS `$STANDARD_INFORMATION` and `$FILE_NAME` attributes.

* **Independent Corroboration & Machine Learning:** Timeline findings should always be cross-referenced against system/event logs (`/var/log/auth.log`, Windows Event Logs), shell histories, browser history, file system journals, and embedded document metadata. While machine learning models (such as anomaly detection classifiers trained on authentic vs. forged metadata) can assist in flagging suspicious files, they yield probabilities rather than definitive proof and can be evaded by sophisticated attackers—making independent corroboration essential.
