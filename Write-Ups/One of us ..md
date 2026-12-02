# One of Us

**Date:** October 29, 2025

## Executive Summary

We began a new job as threat hunters at Sea-Snail Security and discovered a malicious connection to a client’s computer. After detecting and deleting the original malware, the client continued to report unusual behavior.

A closer inspection revealed that the malware had created additional files. The antivirus software did not identify them as malicious, so we needed another way to examine them.

### Objectives

- Find an efficient way to scan multiple files with a web-based antivirus service.
- Identify the suspicious file and record its hash signature.

## Findings and Analysis

### Finding: `Fileetc.exe`

**Description:** A potentially malicious file found in a directory containing 272 other files.

The file may have been created by the original malware as a persistence mechanism. We submitted the files to the antivirus service and found that `Fileetc.exe` was flagged as infected.

**MD5 hash:** `[Add the hash here]`

## Methodology

### Tools and Technologies

- **ClamAV API:** Used to authenticate and submit files for scanning.
- **cURL:** Used to send HTTP requests to the API.
- **Shell scripting:** Used to automate scans across the files and save the results.
- **Linux terminal commands:**
  - `cat` to display file contents.
  - `grep` to search the scan results.
  - `ls`, `pwd`, and `cd` to list files, show the current directory, and navigate the filesystem.

## Investigation Process

### 1. Review the files

I first inspected the directory and counted the files. There were 272, so scanning each file manually through the website would take too long.
![Photo.jpeg](./img/oneofus1.jpeg)

### 2. Authenticate with the API

To submit files through the API, I first needed an authentication token. I used cURL to request one:

```bash
curl -k -X POST "https://clamav-ui.com/api/auth"
The API returned a token that could be used in later requests.
3. Test a scan request
With the token, I tested the scan endpoint using one file:
The request returned a scan result, confirming that the API could be used to submit files.
4. Automate the scans
Scanning all 272 files one by one would be inefficient, so I used a shell loop to submit each file and append the results to a text file:
for f in *; do
  curl -k -X POST "https://clamav-ui.com/api/v1/scan" \
    -H "Authorization: JWT <TOKEN>" \
    -F "file=@$f" >> "$HOME/Desktop/results.txt"
  printf '\n' >> "$HOME/Desktop/results.txt"
done
grep -i "infected" "$HOME/Desktop/results.txt"
The result identified Fileetc.exe as infected. I recorded its MD5 hash to complete the challenge.
Conclusion
Automating the API requests made it practical to scan all 272 files. The scan results identified Fileetc.exe as the suspicious file.

