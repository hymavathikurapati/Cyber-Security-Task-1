# Cyber Security Internship – Task 1

## Local Network Port Scanning Using Nmap

### Objective
To learn how to identify open ports and understand network service exposure using Nmap.

### Tools Used
- Nmap 7.993
- Windows PowerShell
- Notepad

### Implementation
1. Installed Nmap on Windows.
2. Identified the local IP address using ipconfig.
3. Identified the local network range.
4. Performed a TCP Connect scan on the local computer using Nmap.
5. Identified open and closed TCP ports.
6. Saved the scan results in a text file.
7. Prepared a security risk analysis.

### Command Used

```powershell
nmap -sT 127.0.0.1
```

### Scan Results

| Port | State | Service |
|---|---|---|
| 135 | Open | MSRPC |
| 445 | Open | Microsoft-DS |
| 9080 | Open | GLRPC |

### Security Analysis
Potential risks and security recommendations for the identified ports are documented in `security-analysis.txt`.

### Files Included
- my-laptop-scan.txt
- scan-results.png
- security-analysis.txt

### Conclusion
This task helped me understand Nmap, TCP port scanning, open ports, network services and basic security risks.

### Authorization
The scan was performed against my own computer using localhost (127.0.0.1). The shared PG Wi-Fi network was not scanned.