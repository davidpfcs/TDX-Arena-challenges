# Imperial Memory

**Date:** October 31, 2025

## Executive Summary

Jules, a cybersecurity researcher, was leaving his office for a new job. When asked, “What is the secret of your success?”, he laughed and promised that the answer would be on the desktop the next day.

The next morning, a file appeared on the desktop with a note that read: “Always keep this in your memory.”

### Objectives

- Inspect the memory dump for clues to unlock the archive.
- Analyze the extracted files and find the flag, which is an MD5 hash.

## Findings and Analysis

### Finding 1: Windows profiles in the memory dump

The memory dump, `Emperor.vmem`, matched several possible Windows profiles. The investigation used `Win10x64_15063`.

Profiles identified:

- `Win10x64_17134`
- `Win10x64_14393`
- `Win10x64_10586`
- `Win10x64_16299`
- `Win2016x64_14393`
- `Win10x64_17763`
- `Win10x64_15063`

### Finding 2: Clues in the memory dump

The memory dump contained strings related to Jules, `gift.7z`, and a possible password. These clues helped unlock the archive.

### Finding 3: Files hidden in the DOCX

The `suspicious.docx` file appeared to contain no useful text when opened normally. A DOCX file is a ZIP archive containing document files, including XML. Inspecting its contents revealed `Secrets.txt`.

### Finding 4: `Secrets.txt`

The extracted `Secrets.txt` file contained Jules’s notes. It provided the information needed to calculate the challenge’s MD5 flag.

## Methodology

### Tools and Technologies

- **Volatility:** An open-source memory forensics framework written in Python.
- **Strings:** A Sysinternals utility that finds and prints readable text embedded in binary files.
- **`grep`:** Used to search command output for relevant terms.
- **`md5sum`:** Used to calculate the MD5 hash.

## Investigation Process

### 1. Inspect the provided files

The challenge included `Emperor.vmem` and `gift.7z`. The archive was password-protected, so I first needed to find its password.
![res](../img/im1.png)

### 2. Examine the memory dump

I used Volatility to inspect the memory dump and identify possible Windows profiles. I also searched the extracted memory data for passwords and hashes, but did not find a useful password that way.
![res](../img/im2.png)

### 3. Search the memory dump for clues

I used `strings` to extract readable text from the memory dump, then searched the output for terms connected to the challenge:

strings Emperor.vmem | grep -Ei 'password|7z|gift|Jules' > output.txt

Searching output.txt revealed a possible password. I tried it on gift.7z, and it successfully unlocked the archive.
![res](../img/im3.png)

### 4. Inspect the suspicious DOCX file
Unfortunately, unlocking the archive was not the end of the investigation. When I opened `suspicious.docx`, it only said, “I am empty!” I was sure there was still a clue, but after spending a long time inspecting the file, I could not find anything useful at first.

Then I reconsidered the file itself. The initial file did not need to be a `.7z` archive to contain a DOCX document. Since `.docx` files are ZIP archives containing folders, XML files, and other content used to represent text, images, and document formatting, I changed the file extension and opened it as an archive.

After extracting its contents, I found a file called `Secrets.txt`. It contained Jules’s secrets of success. I used `md5sum` on that file to calculate the MD5 hash, which was the flag I needed.

I extracted the DOCX contents and found Secrets.txt, which contained Jules’s notes.
![res](../img/im4.png)

### 5. Calculate the MD5 flag
I calculated the MD5 hash of Secrets.txt: md5sum Secrets.txt The resulting hash was the flag for the challenge.

### Conclusion
The password for gift.7z was hidden in readable strings from the memory dump. The archive contained a DOCX file that appeared empty, but inspecting the DOCX as a ZIP archive revealed Secrets.txt. Calculating the file’s MD5 hash produced the flag.

This challenge showed the value of changing investigative approaches when one path stops producing useful results. The memory dump provided the archive password, while inspecting the DOCX structure revealed the final clue.Keep in mind that TDX sometimes offers multiple ways to solve the same challenge. You can try Python scripts or other approaches too—this is what worked for me.Keep in mind that TDX sometimes offers multiple ways to solve the same challenge. If you find another interesting way to solve it, reach out to me! 😄