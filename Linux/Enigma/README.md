
# HTB - Enigma | Write-up

## 1. Introduction

**Platform:** Hack The Box  
**Machine:** Enigma  
**Operating System:** Linux  
**Difficulty:** Easy  
**Target IP:** `10.129.163.9`

### Overview

This write-up documents the security assessment of the Enigma machine on Hack The Box.

The objective is to identify exposed services, investigate potential vulnerabilities, obtain initial access, and analyze the system to understand the privilege escalation paths.

During the assessment, several technologies and services were encountered:

- NFS
- Roundcube Webmail
- OpenSTAManager
- MySQL
- OliveTin

The assessment demonstrates how information disclosure, weak credential management, and vulnerable application configurations can be chained together to compromise a Linux system.

---

## 2. Reconnaissance

### 2.1. Port Scanning

The first step is to identify the services running on the target machine.

An Nmap scan was performed against all TCP ports to identify available services and their versions.

```bash
nmap -A -n -Pn -p- 10.129.163.9
```

The scan returned multiple open ports. However, since the initial investigation focused on identifying NFS shares, particular attention was paid to port `2049`.

![Nmap Scan](images/nmap-scan.png)

### 2.2. NFS Enumeration

Port `2049` is the default port commonly used by NFS (Network File System).

To identify directories exported by the NFS server, the following command was used:

```bash
showmount -e 10.129.163.9
```

The server returned an exported directory:

```text
/srv/nfs/onboarding
```

This revealed an accessible NFS export containing potentially useful information.

**Task 1 Answer:** `/srv/nfs/onboarding`

![NFS Exports](images/nfs-exports.png)

---

## 3. NFS Share Analysis

### 3.1. Mounting the NFS Share

After identifying the exported directory, it was mounted locally to inspect its contents.

First, a local directory was created:

```bash
mkdir nfs
```

Then, the remote NFS export was mounted:

```bash
mount -t nfs 10.129.163.9:/srv/nfs/onboarding ./nfs
```

The directory was now accessible locally.

Next, its contents were listed:

```bash
ls -la nfs
```

The following file was discovered:

```text
New_Employee_Access.pdf
```

![NFS Files](images/nfs-files.png)

### 3.2. Analyzing the Onboarding Document

The PDF document contained information intended for new employees, including account access information.

After examining the document, an onboarding password was identified.

The password was subsequently confirmed to work with the employee account.

**Task 2 Answer:** `Enigma2024!`

![Onboarding Document](images/onboarding-document.png)

---

## 4. Webmail Enumeration

### 4.1. Identifying the Mail Server

The onboarding document and collected information revealed the following domain names:

- `enigma.htb`
- `mail001.enigma.htb`

To access these resources by hostname, entries were added to the local `/etc/hosts` file:

```text
10.129.163.9 enigma.htb
10.129.163.9 mail001.enigma.htb
```

The webmail service was then accessed through:

```text
http://mail001.enigma.htb
```

The application was identified as Roundcube Webmail.

### 4.2. Accessing Kevin's Mailbox

Using the onboarding credentials, access to Kevin's mailbox was successfully obtained.

While reviewing the mailbox, an interesting email from another employee, Sarah, was discovered.

The email headers contained the following information:

```text
X-Mailer: swaks v20240103.0
jetmore.org/john/code/swaks/
```

This indicated that the email had been sent using the command-line email testing utility Swaks.

The mailbox also provided an opportunity to investigate whether other employee accounts had reused the onboarding password.

### 4.3. Identifying Sarah's Account

The same onboarding password was found to work with Sarah's webmail account.

This confirmed that the employee had not changed the initially issued password.

As a result, access to Sarah's mailbox was obtained.

**Task 3 Answer:** `sarah`

---

## 5. OpenSTAManager Discovery

### 5.1. Identifying the OpenSTAManager Instance

After accessing Sarah's mailbox, an email from `it@enigma.htb` was discovered.

The message contained information about an internal IT support application.

The following details were provided:

```text
URL: http://support_001.enigma.htb
Username: admin
Password: Ne3s4rtars78s
```

The hostname was added to `/etc/hosts`:

```text
10.129.163.9 support_001.enigma.htb
```

The application was then accessed through the browser.

The login credentials provided in the email successfully authenticated against the application.

**Task 4 Answer:** `support_001.enigma.htb`

![OpenSTAManager Login](images/openstamanager-login.png)

### 5.2. Identifying the Application Version

After logging in, the Information section was opened to inspect the application details.

The application was identified as:

```text
OpenSTAManager 2.9.8
```

Knowing the exact application version was important for identifying publicly documented security vulnerabilities.

![OpenSTAManager Version](images/openstamanager-version.png)

---

## 6. OpenSTAManager Vulnerability Analysis

### 6.1. CVE Identification

After identifying the OpenSTAManager version, publicly available vulnerability information was researched.

A relevant vulnerability was identified:

**CVE-2025-69212**

The vulnerability affects OpenSTAManager versions up to and including 2.9.8.

It concerns OS command injection in the P7M file decoding functionality.

The issue allows operating system commands to be injected through the vulnerable file-processing functionality.

The vulnerability was relevant to the version running on Enigma.

**Task 5 Answer:** `CVE-2025-69212`

### 6.2. Vulnerability Validation

A publicly available proof of concept was used in the authorized HTB environment to validate the vulnerability.

The successful validation demonstrated that the application could be abused to execute operating system commands on the underlying server.

This provided the basis for investigating the server environment and identifying additional information.

![OpenSTAManager PoC](images/openstamanager-poc.png)

### 6.3. Initial Access

Further testing demonstrated that the vulnerable application could provide an interactive shell in the laboratory environment.

The successful connection confirmed that the application vulnerability could be used to obtain access to the underlying Linux system.

![Initial Access](images/initial-access.png)

---

## 7. Database Enumeration

### 7.1. Locating Application Configuration Files

After obtaining access to the server, the OpenSTAManager installation directory was investigated.

The application files were located under:

```text
/var/www/html/openstamanager
```

Configuration files were examined because they can contain database connection parameters.

The following file was particularly interesting:

```text
config.inc.php
```

The file contained database connection information:

```text
Database username: brollin
Database password: Fri3nds@9099
```

These credentials provided access to the MySQL database used by OpenSTAManager.

![Database Configuration](images/database-config.png)

### 7.2. Accessing MySQL

The database was accessed using the discovered application credentials.

After authentication, the available databases were enumerated:

```sql
SHOW DATABASES;
```

Three databases were returned:

- `information_schema`
- `performance_schema`
- `openstamanager`

The first two are standard MySQL system databases, while `openstamanager` contains the application's data.

The application database was selected:

```sql
USE openstamanager;
```

Next, all available tables were listed:

```sql
SHOW TABLES;
```

The database contained 221 tables.

### 7.3. Discovering User Accounts

During database enumeration, the following table was identified as particularly interesting:

```text
zz_users
```

The table contained information about application users.

Its records were inspected:

```sql
SELECT * FROM zz_users;
```

Two accounts were identified:

- `admin`
- `haris`

The password fields contained bcrypt password hashes rather than plaintext passwords.

![MySQL Users](images/mysql-users.png)

---

## 8. Password Recovery and User Access

### 8.1. Analyzing the Password Hash

The password hash associated with the `haris` account was extracted for offline password auditing.

The hash format was identified as bcrypt.

A wordlist from the SecLists repository was selected:

```text
Pwdb_top-100000.txt
```

The hash was successfully matched against a candidate in the wordlist.

The recovered password was:

```text
bestfriends
```

**Task 6 Answer:** `bestfriends`

### 8.2. Switching to the Haris Account

The recovered credentials were used to authenticate as the Linux user `haris`.

After successful authentication, the user's home directory was inspected:

```text
/home/haris
```

The following file was discovered:

```text
user.txt
```

This file contained the user flag.

**User Flag:** `7958750a23b27bce613da42bd29dd1e4`

![User Flag](images/user-flag.png)

### 8.3. SSH Key-Based Access

For convenience during the remaining investigation, SSH key-based authentication was configured for the `haris` account within the authorized laboratory environment.

An Ed25519 key pair was generated, and the public key was configured for the account.

This allowed subsequent SSH connections without repeatedly entering the account password.

![SSH Access](images/ssh-access.png)

---

## 9. Internal Service Enumeration

### 9.1. Discovering Port 1337

After obtaining access as `haris`, the internal network services were investigated.

The following command was used to identify listening services:

```bash
ss -tulpn | grep ':1337'
```

The output showed a TCP service listening on:

```text
127.0.0.1:1337
```

The service was bound to the loopback interface, meaning it was accessible locally from the machine rather than directly through its external network interface.

However, the process name was not displayed in the command output.

### 9.2. Identifying the Application

To investigate the service further, an HTTP request was sent to the local port:

```bash
curl http://127.0.0.1:1337
```

The response contained an HTTP page with the application title:

```text
OliveTin
```

This identified the service running internally on port 1337.

**Task 8 Answer:** `OliveTin`

![OliveTin Curl](images/olivetin-curl.png)

---

## 10. OliveTin Vulnerability Analysis

### 10.1. Accessing the Internal Web Application

Although OliveTin was listening only on the loopback interface, its web interface could be inspected through an SSH local port forwarding connection.

This allowed the locally hosted application to be viewed in a browser from the attacking workstation.

The application was identified as OliveTin version:

```text
3000.10.0
```

![OliveTin Web Interface](images/olivetin-web.png)

### 10.2. Identifying the Vulnerability

After identifying the exact OliveTin version, publicly available vulnerability information was investigated.

The relevant vulnerability was identified as:

```text
CVE-2026-27626
```

This vulnerability describes a command injection issue affecting OliveTin.

The application version identified on Enigma was relevant to the investigation.

**Task 9 Answer:** `CVE-2026-27626`

### 10.3. Analyzing the Backup Database Action

A publicly available proof of concept for the identified vulnerability was examined.

During code analysis, the vulnerable argument associated with the **Backup Database** action was identified.

The argument was:

```text
db_pass
```

This parameter was relevant to the command injection vulnerability.

**Task 10 Answer:** `db_pass`

### 10.4. Identifying the OliveTin API Endpoint

Further inspection of the proof-of-concept implementation revealed the API endpoint responsible for triggering an application action.

The endpoint was:

```text
/api/StartAction
```

This endpoint is used by OliveTin to initiate configured actions.

**Task 11 Answer:** `/api/StartAction`

![OliveTin Analysis](images/olivetin-analysis.png)

---

## 11. Root Flag

After completing the investigation of the internal OliveTin application and its vulnerability, the root flag was obtained in the authorized HTB environment.

The following file contained the root flag:

```text
root.txt
```

**Root Flag:** `741f752c53f1715aacadc442229f62cb`

![Root Flag](images/root-flag.png)

---

## 12. Conclusion

The Enigma machine demonstrated how multiple security weaknesses can be chained together to compromise a Linux environment.

The assessment began with NFS enumeration, which exposed an onboarding document containing employee access information.

The discovered credentials provided access to Roundcube Webmail, where additional employee information and access to the OpenSTAManager application were identified.

The OpenSTAManager vulnerability provided an initial entry point into the Linux server. Subsequent investigation revealed database credentials stored in application configuration files.

Database enumeration exposed user password hashes, allowing the `haris` account credentials to be recovered through offline password auditing.

Finally, internal service enumeration revealed OliveTin running on port 1337. Further investigation identified a command injection vulnerability affecting the application.

### Key Findings

| Finding | Description |
|---|---|
| NFS Exposure | Sensitive onboarding document accessible through an exported share |
| Weak Password Management | Reuse of the initial employee password |
| Credential Disclosure | Database credentials stored in application configuration |
| Password Hash Exposure | User password hashes accessible through MySQL |
| OpenSTAManager | Vulnerable P7M processing functionality |
| Internal Service Exposure | OliveTin accessible through localhost |
| OliveTin | Vulnerable Backup Database action |

### Lessons Learned

This machine highlights several important security principles:

- NFS exports should be restricted to authorized users and networks.
- Employees should change temporary passwords immediately.
- Applications should not expose sensitive credentials in accessible configuration files.
- Password hashes should be protected by strict database access controls.
- Applications should be regularly updated to address known vulnerabilities.
- Internal services should be securely configured and monitored.
- Command execution functionality must be carefully validated and isolated.

Overall, Enigma demonstrates the importance of proper access control, secure credential management, and regular vulnerability management across an organization's infrastructure.

---

**End of Write-up.**
