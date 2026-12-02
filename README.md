# Capstone Project 3 — Digital Forensic Investigation (NIST CFReDS Data Leakage Case)

Forensic investigation of a suspected internal corporate data breach using **Autopsy 4.23.1 (`ewfexport`)**, cryptographic hash verification, and low-level **exFAT / FAT32** filesystem analysis on official **NIST CFReDS Data Leakage Case** removable media images (`rm#1.E01` and `rm#2.E01`).

## Deliverables
- **[Unit4_Assignment1_Ujjwal Sharma.pdf](Unit4_Assignment1_Ujjwal_Sharma.pdf)** — 5-page forensic investigation report including chain-of-custody verification, deleted file & lock-file attribution, quick-format recovery, file masquerading analysis, cross-media MD5 correlation, timeline, tool logs, and screenshots.
- **[screenshots/](screenshots/)** — High-resolution tool output and timeline figures (`fig1`–`fig4`).
- **[evidence/](evidence/)** — Acquisition and hash verification logs (`hash_values.html`, `rm1_export.log`, `rm2_export.log`, `*.info`).

## Key Findings
- **Suspect Attribution:** Deleted Microsoft Office lock file (`~$ecret_project]_proposal.docx`) recovered from `RM#1` (`exFAT`, Volume Serial `0x5C754D3E`) contains the embedded owner string `"Iaman Informant"`.
- **Anti-Forensics (Quick-Format):** `RM#2` (`FAT32`, Volume Serial `0xB4D85399`) was quick-formatted with volume label `IAMAN $_@` (`2015-03-24 17:02:36`) and partitioned at 1.00 GiB on a 3.73 GiB drive.
- **File Masquerading & Exfiltration:** 7 surviving directory clusters and 17 disguised files (`.amr`, `.zip`, `.gif`, `.png`, `.txt`, etc. with `OLE2` and `ZIP/OOXML` headers) were recovered from `RM#2`. Four files share **exact MD5 hashes** with proprietary `Secret Project Data` files on `RM#1`.

## Note on Raw Disk Images
The `.E01` and exported `.raw.*` disk images (up to 3.73 GiB) are excluded via `.gitignore` due to GitHub's 100 MB file size limit. They can be downloaded from the [NIST CFReDS Data Leakage Case Archive](https://cfreds-archive.nist.gov/data_leakage_case/data-leakage-case.html).
