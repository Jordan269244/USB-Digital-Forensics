# USB Digital Forensics Investigation

## Project Overview
This project documents a hands-on digital forensics exercise involving the acquisition and examination of a USB storage device. The objective was to learn forensic imaging, evidence preservation, file system examination, and cryptographic hash verification.

## Tools Used
- **FTK Imager:** Created and verified a forensic E01 image.
- **Autopsy:** Examined files, metadata, and filesystem structures.
- **PowerShell:** Calculated SHA-256 hashes and compared file integrity.

## Technical Skills Demonstrated

- **Digital Forensics:** Evidence acquisition, preservation, and examination.
- **Forensic Imaging:** Creating E01 forensic images using FTK Imager.
- **Filesystem Analysis:** Examining FAT32 partitions, directory structures, and unallocated space.
- **File Integrity:** Calculating and comparing MD5 and SHA-256 hashes.
- **Evidence Analysis:** Reviewing file metadata and identifying potentially relevant artifacts using Autopsy.
- **PowerShell:** Using command-line tools to calculate cryptographic hashes.
- **Documentation:** Recording investigative procedures, observations, and limitations.

## Investigation Activities

### 1. Forensic Acquisition
- Identified a PNY USB storage device.
- Examined its FAT32 filesystem.
- Created an E01 forensic image using FTK Imager.
- Enabled image verification during acquisition.

### 2. Filesystem Examination
- Examined the partition structure.
- Identified the root directory and unallocated space.
- Observed zero-filled data in selected unallocated regions.
- Examined filesystem contents and metadata.

### 3. Hash Verification
- Calculated SHA-256 hashes for sample files.
- Modified a copy of a sample text file.
- Compared the original and modified hashes.
- Observed that a small content change produced a completely different hash.

### 4. Evidence Examination
- Used Autopsy to examine sample text files.
- Reviewed file metadata, file sizes, and cryptographic hashes.
- Observed that some timestamps were unavailable or displayed as zero.

## Key Findings
- Cryptographic hashes can help identify changes to file contents.
- Forensic imaging preserves data beyond files visible through ordinary file browsing.
- Unallocated space may contain remnants of deleted files, although recovery is not guaranteed.
- Image verification helps establish the integrity of acquired evidence.

## Lessons Learned
This exercise provided practical experience with forensic acquisition, filesystem examination, evidence integrity, and documentation. It also reinforced the importance of preserving original evidence and conducting examinations on forensic images.

## Limitations
This was a controlled practice exercise using a USB storage device. The unallocated space examined contained zero-filled data, and no deleted files were successfully recovered. This exercise does not represent a full forensic investigation of a suspect's computer.

## Screenshots
Screenshots documenting the acquisition, examination, and hash comparison will be added to this repository.
