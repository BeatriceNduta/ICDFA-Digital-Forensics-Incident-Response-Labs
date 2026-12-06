# B102 Lab04: Evidence Search Techniques (Metadata)



| Field | Details |
|---|---|
| Institution | International Cybersecurity and Digital Forensics Academy (ICDFA) |
| Course | CIP-B102 - Lab04 Evidence Search Techniques (Metadata) |
| Examiner | Beatrice Nduta |
| Environment | Kali Linux (`kali@kali`) |
| Acquired Evidence Image | `Lab04_USB-Image.NTFS.001` |
| Working Directory | `~/CIP-B102-Lab04_Beatrice_Nduta/` |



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

<img width="1612" height="392" alt="Fig 1 working dir" src="https://github.com/user-attachments/assets/4ae727bf-afe1-4ef6-bb85-a397ba79c2f9" />



---



### Step 2: Evidence File Acquisition

Acquiring the exact target evidence file while preserving its integrity is critical. The evidence image was downloaded into the isolated `searchlab` directory for subsequent read-only analysis.



```bash

wget -q https://www.dropbox.com/<redacted_path>/NTFS.001

ls -l

```

<img width="548" height="182" alt="Fig 2 Evidence file aquisition" src="https://github.com/user-attachments/assets/90a705ed-ab3c-4b7f-8a8c-ad247c0b64a6" />



---



### Step 3: File Verification and Hashing

Generating a cryptographic hash immediately upon acquisition establishes a baseline for evidence integrity. Comparing this hash before and after analysis proves that the evidence was not altered or tampered with during the examination.



```bash

md5sum NTFS.001

```

* **MD5 Hash:** `fa7eecd50a691ab3245653ae91b762b2`



<img width="578" height="228" alt="Fig 3 Original file hashing" src="https://github.com/user-attachments/assets/16fbb300-4896-48ed-8227-5ccf1fb9b5d9" />



---



### Step 4: Inspecting Image Information

Before mounting the image, the `file` utility was used to examine the file header and partition structure of `NTFS.001`.



```bash

file NTFS.001

```

* **Observation:** The output confirms the image contains a DOS/MBR boot sector with a single NTFS partition (`ID=0x7`) starting at sector 128.



<img width="1918" height="276" alt="Fig 4 Image info" src="https://github.com/user-attachments/assets/3762fe47-a4e3-4ee4-a1f0-6c6778ebf7b7" />



---



### Step 5: Mounting the Image as Read-Only

To examine the file system without modifying any underlying metadata or timestamps, the image was attached to a loop device in read-only mode.



```bash

sudo losetup --partscan --find --show --read-only NTFS.001

```

* **Output:** `/dev/loop0` (automatically mounted to `/run/media/kali/NEW VOLUME`).



<img width="672" height="177" alt="Fig 5 read-only" src="https://github.com/user-attachments/assets/656ff2fb-6896-46a7-afb2-abcdfa0ac612" />



---



### Step 6: Viewing the Directory Structure

The `tree` command was executed on the mounted volume to map out the directory hierarchy and identify files of interest.



```bash

tree /run/media/kali/"NEW VOLUME"

```

<img width="1342" height="937" alt="Fig 6 file structure view" src="https://github.com/user-attachments/assets/bec9203d-88b2-4cb4-a543-9bb798c6b1f6" />



---



### Step 7: Recursive File Enumeration

Navigating into the mounted volume, the `find` command was used to recursively list all files and subdirectories starting from the current working directory.



```bash

cd /run/media/kali/"NEW VOLUME"

find .

```

<img width="807" height="416" alt="Fig 7 file find recursively" src="https://github.com/user-attachments/assets/18a13f0c-2c48-429a-b112-132d5fc102f8" />



---



### Step 8: Name-Based Searching and Pattern Matching

To locate specific artifacts, `find` was paired with case-sensitive (`-name`), case-insensitive (`-iname`), wildcard, and extended regular expression (`-regextype egrep`) filters.



**Case-Sensitivity Testing:**

```bash

find ./forTeaching -name hash.txt

find . -name hash.TXT      # Returns no results due to case sensitivity

find . -iname hash.TXT     # Matches ./forTeaching/hash.txt

```

<img width="785" height="530" alt="Fig 8 file and dir search" src="https://github.com/user-attachments/assets/7454992d-6981-4618-b043-da5dfbb9808d" />



**Wildcard Matching:**

```bash

find . -type f -name "h*"

find . -type f -name "h??h*"

find . -type f -name "*123*"

```

<img width="677" height="506" alt="Fig 9 search to match pre-defined parameters" src="https://github.com/user-attachments/assets/a9ee183a-a78e-4685-a28e-2db9f054fba5" />



**Regular Expression (Regex) Matching:**

```bash

find . -type f -regextype egrep -regex ".*[0-9]+\..*"

find . -type f -regextype egrep -regex ".*[A-Z]{3}.*\..*"

```

<img width="762" height="463" alt="Fig 10 regex" src="https://github.com/user-attachments/assets/1f730ba9-56bd-4bf9-8897-581b2d626a11" />



---



### Step 9: Analyzing File Permissions on Mounted Windows Volumes

The `find` command was used to query files with specific permission bits (e.g., `777`), followed by `ls -l` to inspect actual permissions on the `forTeaching` directory.



```bash

find ./forTeaching -type f -perm 777 -print

ls -l ./forTeaching

```

<img width="1260" height="607" alt="Fig 11 file permission view" src="https://github.com/user-attachments/assets/ae8c3cba-23b6-43f1-b471-6eb48e96ea85" />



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

<img width="1181" height="710" alt="Fig 12 mtime changes ctime changes" src="https://github.com/user-attachments/assets/2849ad7a-b751-44b4-99e9-db8c0950a931" />



Next, permissions were modified using `chmod` to test whether metadata updates alter the content modification time (`mtime`):



```bash

echo "test for deletion" > testTimeStamp.txt

sudo chmod 664 testTimeStamp.txt

stat testTimeStamp.txt

```

<img width="1533" height="887" alt="Fig 13 file permission modification vs Mtime" src="https://github.com/user-attachments/assets/7fa60e27-7be3-4bb1-84bf-53878dd1ba14" />



Finally, opening the file in a text editor (`l3afpad`) updated the access time (`atime`) without modifying `mtime` or `ctime`:



```bash

l3afpad testTimeStamp.txt

```

<img width="1358" height="587" alt="Fig 14 leafpad file access" src="https://github.com/user-attachments/assets/89214c4f-fcf3-4437-b817-8e61ab3dd6e1" />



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

<img width="1175" height="702" alt="Fig 15 file permission with -perm=xxx" src="https://github.com/user-attachments/assets/08e82e23-e3a8-4860-9a76-dff05f68ea6e" />



---



### Step 12: Searching by Time and File Size

Time-based (`-cmin`, `-amin`, `-atime`) and size-based (`-size`) filters allow examiners to narrow down recent activity or locate specific file types (such as disk images or logs). Note that time qualifiers use `-n` (less than `n`), `+n` (greater than `n`), and `n` (exact).



```bash

find . -type f -cmin -60

find . -type f -amin -60

sudo find / -type f -atime -1 | grep "test"

```

<img width="991" height="803" alt="Fig 16 Find Changed,modified Files in Last 1 Hour and 24 hours" src="https://github.com/user-attachments/assets/63174b81-5fa1-4430-9fc8-5cc43cd3b50f" />



```bash

find . -size +10M -size -300M

find . -size +20c -size -40c

```

<img width="736" height="596" alt="Fig 17 file size using MBS" src="https://github.com/user-attachments/assets/4738eed8-895d-4d13-9d89-6ff1d79ee06b" />



---



### Step 13: Searching by File Ownership

In multi-user environments, filtering by user ownership isolates artifacts belonging to a specific account.



```bash

find /home -user kali -iname "*.txt"

```

<img width="1472" height="888" alt="Fig 18 finding particular user files" src="https://github.com/user-attachments/assets/3a276486-43d9-4a42-8ff0-6df19fb89315" />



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

<img width="1252" height="817" alt="Fig 19 date and time modification" src="https://github.com/user-attachments/assets/8bb068ab-b55c-41de-b7f1-7f388ffd9b21" />

<img width="797" height="472" alt="fig 20 Date and time change,revert rerun" src="https://github.com/user-attachments/assets/0374ec77-7bc1-46ae-a47f-cfbcb7ca7942" />



2. **Direct Timestomping via `touch`:** After restoring the accurate system clock, `touch` was used to forge future timestamps (`2035-01-23`) on `fakeTime2.txt` and copy those forged timestamps onto `fakeTime3.txt`:

   ```bash

   touch -a -m -t 203501231145.20 fakeTime2.txt

   touch fakeTime3.txt -r fakeTime2.txt

   stat fakeTime3.txt

   ```

   <img width="943" height="726" alt="Fig 21 faketime file creation and writting" src="https://github.com/user-attachments/assets/6755294e-2ab1-4481-bfbf-55706fb1b5e6" />



3. **Command History Artifacts (Anti-Anti-Forensics):** Checking `history | tail` revealed that the bash history recorded the exact timestomping commands executed by the user, providing an independent artifact of tampering.

   ```bash

   history | tail

   ```

<img width="990" height="472" alt="Fig 22 Anti-anti-forensics" src="https://github.com/user-attachments/assets/114db0da-c8a4-434a-a616-74bdbc3f1fe2" />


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
