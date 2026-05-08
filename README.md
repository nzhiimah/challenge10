# Challenge 10 : Anonymous FTP Login

### Objective:
- To test whether the FTP service allows anonymous login
- To verify if a user can access directory listings without authentication

### Tools Used :
| Tool                | Purpose                     |
| ------------------- | --------------------------- |
| Kali Linux Terminal | Run FTP commands            |
| ftp command         | Connect to FTP server       |
| Metasploitable 2 VM | Target machine (FTP server) |

### Target Information :
| Item      | Value            |
| --------- | ---------------- |
| Target IP | `192.168.83.129` |
| Service   | FTP (Port 21)    |
| OS        | Metasploitable 2 |

<img width="716" height="231" alt="Screenshot 2026-05-08 164244" src="https://github.com/user-attachments/assets/29b45bde-3b4a-461c-b65e-e643d9179ed0" />
<br>

---
### Steps :
1. Connect to FTP Server

Command :
```
ftp 192.168.83.129
```
---

2. Login Using Anonymous Account

Input:
```
Name: anonymous
Password: anonymous
```
Result:
```
230 Login successful
```
<img width="638" height="219" alt="Screenshot 2026-05-08 164431" src="https://github.com/user-attachments/assets/e96e48fd-250c-451d-a00b-3afb2ab5c584" />
<br>

---
3. List Directory Contents

Command:
```
ls
```
<img width="456" height="91" alt="Screenshot 2026-05-08 164513" src="https://github.com/user-attachments/assets/0acc842e-9423-477b-9b08-d68ea534bcc4" />
<br>

---
### Findings :

| Check                   | Result                      |
| ----------------------- | --------------------------- |
| Anonymous Login         | Allowed                     |
| Directory Listing       | Successful                  |
| Authentication Required | No                          |
| Access Level            | Unauthenticated user access |

### Conclusion
- FTP service is misconfigured
- Anonymous access is enabled
- Directory listing is publicly accessible without authentication
