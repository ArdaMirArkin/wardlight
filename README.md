# >_ wardlight

A read-only security check for Windows PCs, explained in plain English.

**Status: early development.** Not ready to be relied on for security decisions.

<img width="1180" height="710" alt="Wardlight window with sample data" src="https://github.com/user-attachments/assets/fcfb796a-394e-4f20-a186-e1cc9dd1b4d1" />

*Sample data.*

## What it does

- Reads the list of installed applications.
- Checks a small, hand-written set of known vulnerabilities (CVEs), with sources.
- Uses `winget` to list applications that have a newer version.
- Checks a few Windows settings: firewall, Remote Desktop, SMBv1, Event Log, Microsoft Defender.
- Exports the results as an HTML report.

## What it does not do

- It is not an antivirus and does not look for malware.
- It does not change settings, install updates or remove anything.
- It does not scan other computers or your network.
- A clean result does not mean the PC is secure.

## CVE coverage

Only these 10 applications, with one or two issues each:

WinRAR, 7-Zip, Google Chrome, Notepad++, Node.js, LibreOffice, Wireshark, VLC, PuTTY, Git

Everything else is **not** checked for vulnerabilities.

"Outdated" means that `winget` found a newer version. It is not a confirmed vulnerability.

## Availability

There is no public download yet. The source code is not published.

Planned platform: Windows 10 and 11, with `winget` for the general update check.

## Privacy

Wardlight does not upload your results. The update check runs `winget`, which connects to its package source.

Reports describe weaknesses of your computer. Be careful where you share them.

## Feedback

Do you work in IT support? Open an issue and tell us what you would want this tool to check.
