B102 LAB 03: ACQUIRING A USB IMAGE WITH EXTERRO FTK IMAGER
==========================================================

Student     : Beatrice Nduta
Course      : CIP-B102 Foundations of Computer and Digital Forensics
              (Module 3: 7_USB_Image_Acquisition)
Institution : International Cybersecurity and Digital Forensics Academy (ICDFA)
Date of work: 3 December 2026

Educational lab work on my own USB flash drive. The acquired image file is
NOT included in this repository.


1. OVERVIEW
-----------
This lab is a walkthrough of creating a text file on a JetFlash Transcend 4GB
USB flash drive (serial AA00000000000485, 4,051,697,664 bytes) and acquiring a
forensic image of the whole physical drive with Exterro FTK Imager. The image
was verified with the tool's built-in MD5 and SHA1 checks and then
independently with SHA-256. The image documented here was trial no. 3.


2. LAB DETAILS
--------------
Institution     : ICDFA
Course          : CIP-B102 (Module 3: 7_USB_Image_Acquisition)
Examiner        : Beatrice Nduta
Environment     : Exterro FTK Imager 8.3.1.6, Windows 11 Pro (build 26300),
                  Intel Core i7-1255U, 8 GB RAM
Evidence image  : Lab03_USB-Image.001
Working path    : C:\Users\name\Documents\PDFI\Assignments\B102\Lab03\USB-Image\Lab03_USB-Image.001


3. EVIDENCE SUMMARY
-------------------
Case / Evidence no. : B102-Lab03-001 / EV-001
Description         : USB Image Acquisition (Notes: Image Type: dd)
Source device       : JetFlash Transcend 4GB USB Device (\\.\PHYSICALDRIVE1)
                      removable, USB interface
Source size         : 4,051,697,664 bytes (3864 MB)
Geometry            : 492 cylinders, 255 tracks/cylinder, 63 sectors/track,
                      512 bytes per sector
Sector count        : 7,913,472
File system         : FAT32, volume label NONAME, Partition 1 (3863 MB)
Image type          : RAW (dd), fragment size 0 (single file), compression 0,
                      no AD encryption
Test file           : Beatrice_Nduta.txt (135 bytes), created 03/12/2026 20:58
MD5                 : 21b400a97f3f237d403c32d333544a0d   (Match)
SHA1                : 467ac05cada1e68ca02c09e6d22ccaa6a26aeb8a   (Match)
SHA-256 (image)     : 3C647A7021F0FED19899C4BDBE68E11212D2E564CEAACD7A2EBBBDE575A3AF41
SHA-256 (raw drive) : 3c647a7021f0fed19899c4bdbe68e11212d2e564ceaacd7a2ebbbde575a3af41
Bad blocks          : None found in image


4. STEPS
--------
Step 1 - FTK Imager version (Figure 1)
  Help > About FTK Imager. Version: Exterro FTK Imager 8.3.1.6.

Step 2 - Create a file on the external drive (Figure 2)
  Created a new file in Notepad++ with a short message about myself and saved
  it on the USB drive (D:) as Beatrice_Nduta.txt (firstname_lastname.txt).

Step 3 - Create the disk image with FTK Imager (Figures 3 to 9)
  a) File > Create Disk Image > Physical Drive > select the JetFlash Transcend
     4GB USB Device > Finish (Figure 3).
  b) Add the image destination, select image type RAW (dd), and fill in the
     evidence item information: case B102-Lab03-001, evidence EV-001,
     examiner Beatrice Nduta (Figure 4).
  c) Choose the destination folder, name the image Lab03_USB-Image, set the
     fragment size to 0 so the image is a single file, and click Finish
     (Figure 5).
  d) Click Start and wait. Do not unplug the USB drive until the image is
     complete (Figure 6).
  e) FTK Imager verified the image: MD5 and SHA1 matched and no bad blocks
     were found (Figure 7).
  f) The image summary records case, host and source drive details and the
     computed hashes (Figures 8 and 9).

Step 4 - Image hashing (Figures 10 and 11)
  Get-FileHash -Algorithm SHA256 -LiteralPath "<path>\Lab03_USB-Image.001"
  The raw drive was hashed with a PowerShell script that reads the device in
  1 MB chunks (see Challenges).

Step 5 - Hash comparison
  The hashes were a MATCH:
  Acquired image : 3C647A7021F0FED19899C4BDBE68E11212D2E564CEAACD7A2EBBBDE575A3AF41
  Raw drive      : 3c647a7021f0fed19899c4bdbe68e11212d2e564ceaacd7a2ebbbde575a3af41
  (Identical; only the letter case differs.)

Step 6 - Confirm the file in the acquired image (Figure 12)
  File > Add Evidence Item > Image File, browse to Lab03_USB-Image.001, expand
  Partition 1 > NONAME [FAT32] > [root], and open Beatrice_Nduta.txt.
  Content:
    Hello my name is Beatrice Nduta.
    I am an IT Technician aspiring to be the best Forensic Investigator of my
    generation.
    Thank you.


5. CHALLENGES AND SOLUTION (Figure 13)
--------------------------------------
Problem : Get-FileHash does not accept a raw device path such as
          \\.\PHYSICALDRIVE1 directly (Resolve-Path cannot find it).
Solution: The source USB was read in 1,048,576-byte (1 MB) chunks through a
          .NET FileStream and hashed incrementally with SHA-256, while
          Lab03_USB-Image.001 was hashed directly with Get-FileHash.
          Run PowerShell as Administrator to read a physical drive.

PowerShell script used (as shown in Figure 11):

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


6. LIMITATIONS AND NOTES
------------------------
- No hardware or software write blocker is documented in this lab. In a real
  case a write blocker must be used before imaging.
- The hashing script treats any read error as the end of the drive
  (catch { break }). The matching SHA-256 shows the whole drive was read.
- This write-up documents trial no. 3; earlier trials are not recorded.
- Dates in screenshots are day/month/year (03/12/2026 = 3 December 2026).


7. SUMMARY
----------
- The lab took approximately 5 hours (acquire, examine and write the report).
- A 4 GB USB drive was imaged as RAW (dd) into a single file with FTK Imager.
- The image was verified by FTK Imager (MD5 and SHA1 match, no bad blocks) and
  independently with SHA-256.
- The test file was found and read inside the acquired image.
- The main challenge was hashing the raw drive, solved with .NET chunked reads.


8. REPOSITORY CONTENTS
----------------------
README.md     Markdown report with screenshots (renders on GitHub)
README.txt    This plain-text version
screenshots/  Figures 1 to 13:
  fig01_ftk_imager_version.png
  fig02_test_file_on_usb_drive.png
  fig03_select_source_drive.png
  fig04_evidence_item_information.png
  fig05_image_destination_settings.png
  fig06_image_creation_in_progress.png
  fig07_verify_results.png
  fig08_image_summary_case_and_host.png
  fig09_image_summary_source_and_hashes.png
  fig10_sha256_of_acquired_image.png
  fig11_sha256_of_raw_drive_script.png
  fig12_acquired_image_contents.png
  fig13_get_filehash_error.png

The acquired image Lab03_USB-Image.001 (about 3.8 GB) is NOT included: it is
evidence and exceeds GitHub's file size limit.


9. ETHICS AND DISCLAIMER
------------------------
- Carried out on my own USB drive for educational purposes only.
- The Windows username is redacted in the uploaded screenshots.
