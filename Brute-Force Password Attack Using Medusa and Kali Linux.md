# Brute Force Password Attacks Using Medusa and Kali Linux

## 1. Introduction

Brute force attacks are techniques used in information security assessments to evaluate the resilience of authentication mechanisms against systematic credential discovery attempts. This procedure consists of testing combinations of usernames and passwords until valid credentials are identified.

In this laboratory, **Kali Linux** was used as the attack operating system, with **Medusa** as the primary tool. Medusa is a framework designed to perform automated authentication testing against different network services and protocols.

The testing environment consisted of **Metasploitable2**, an intentionally vulnerable operating system developed for educational purposes and practical information security exercises.

Authentication tests were performed against three services:

- **FTP (File Transfer Protocol):** assessment of the authentication mechanism provided by the FTP service.
- **HTTP (DVWA):** authentication testing against the Damn Vulnerable Web Application (DVWA).
- **SMB (Server Message Block):** assessment of the authentication mechanism and identification of users through information enumeration.

The main purpose of this laboratory was to understand how brute force attacks work, how to use username and password lists (*Wordlists*), how to identify valid credentials, and the importance of implementing security mechanisms to protect authentication services against unauthorized login attempts.

## 2. Objectives

### 2.1. General Objective

Perform controlled brute force tests using the Medusa tool on Kali Linux, assessing the security of authentication mechanisms in FTP, HTTP, and SMB services provided by the intentionally vulnerable Metasploitable2 environment.

### 2.2. Specific Objectives

- Understand how brute force attacks work and their application in security assessments.
- Learn how to use Medusa to automate authentication attempts.
- Create and use username and password lists (*Wordlists*).
- Identify potentially valid credentials in FTP, HTTP, and SMB services.
- Use Enum4linux to enumerate information related to the SMB service.
- Analyze the results obtained during testing.
- Understand the importance of strong password policies and protection mechanisms against brute force attacks.

## 3. Development

### 3.1. Environment Setup

Initially, the laboratory environment was configured using two virtual machines:

- **Attack Machine:** Kali Linux, responsible for running security assessment tools and authentication tests.
- **Target Machine:** Metasploitable2, an intentionally vulnerable operating system used as the testing environment.

The target machine's IP address was identified as `IP` and used as a reference in the commands executed throughout the laboratory.

All tests were performed exclusively within the controlled virtual environment, without interacting with third-party systems.

### 3.2. FTP Brute Force Testing

The first procedure consisted of assessing the FTP service provided by Metasploitable2.

Initially, an attempt was made to connect to the target machine's FTP service using the following command:

```bash
ftp IP
```

Next, two wordlists were created: one containing possible usernames and another containing possible passwords.

**Creating the username list:**

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

**Creating the password list:**

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

After creating the lists, Medusa was used to perform automated authentication tests against the FTP service.

**Executing the test:**

```bash
medusa -h IP -U users.txt -P pass.txt -M ftp -t 6
```

**Parameter description:**

- `-h`: specifies the target system's IP address.
- `-U`: specifies the file containing the username list.
- `-P`: specifies the file containing the password list.
- `-M ftp`: selects the FTP authentication module.
- `-t 6`: sets the number of parallel tasks used by the module.

The execution allowed the tool to test combinations of usernames and passwords previously defined, making it possible to verify whether the FTP service accepted any credentials included in the lists.

### 3.3. Brute Force Testing Against the DVWA Web Application (HTTP)

In the second stage, authentication testing was performed against the DVWA (*Damn Vulnerable Web Application*) web application provided by Metasploitable2.

The following URL was used to access the authentication page:

```text
http://IP/dvwa/login.php
```

Medusa was used again to perform the tests, this time through its HTTP authentication module.

The following command was executed:

```bash
medusa -h IP -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

**Additional parameter description:**

- `-M http`: selects the HTTP authentication module.
- `-m PAGE`: specifies the authentication page path.
- `-m FORM`: defines the fields and parameters submitted through the login form.
- `^USER^`: placeholder replaced with a username from the list.
- `^PASS^`: placeholder replaced with a password from the list.
- `FAIL`: defines the message used to identify an unsuccessful authentication attempt.
- `-t 6`: sets the number of parallel tasks.

In this procedure, Medusa performs authentication attempts using the available username and password combinations, analyzing the responses returned by the web application.

Successful authentication detection depends on correctly configuring the form parameters and identifying the responses returned by the application.

### 3.4. SMB User Enumeration

In the third stage, information enumeration was performed against the SMB (*Server Message Block*) service provided by the target machine.

The **Enum4linux** tool was used for this activity. It allows the collection of information about shared resources, users, groups, and other data related to SMB and NetBIOS services.

The following command was used:

```bash
enum4linux -a IP | tee enum4_output.txt
```

**Parameter description:**

- `enum4linux`: executes the enumeration tool.
- `-a`: requests a comprehensive set of enumeration checks.
- `IP`: target machine's IP address.
- `|`: redirects the command output.
- `tee`: displays the results in the terminal while simultaneously saving them to a file.
- `enum4_output.txt`: file used to store the enumeration results.

After execution, the generated file was accessed using the following command:

```bash
less enum4_output.txt
```

Analyzing the collected information makes it possible to identify data that helps understand the SMB service's exposure, including potential usernames that may be used in subsequent security assessments.

### 3.5. SMB Authentication Testing

After the enumeration stage, new username and password lists were created to perform authentication tests against the SMB service.

**Creating the username list:**

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

**Creating the password list:**

```bash
echo -e "n123456\npassword\nwelcome\nmsfadmin" > senhas_spray.txt
```

With the lists prepared, the Medusa `smbnt` module was used to assess the SMB authentication mechanism.

**Command used:**

```bash
medusa -h IP -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Parameter description:**

- `-h`: specifies the target machine's IP address.
- `-U`: specifies the file containing the usernames.
- `-P`: specifies the file containing the passwords used in the tests.
- `-M smbnt`: selects the SMB NT authentication module.
- `-t 2`: sets the number of parallel tasks per host.
- `-T 50`: sets the maximum number of hosts processed concurrently.

In this laboratory, three user accounts and four possible passwords were used, resulting in a total of **12 authentication combinations**.

The parallelism configuration was kept relatively limited to control the intensity of requests and allow observation of the service's behavior during testing.

**Technical note:** The `-t` and `-T` parameters control parallel tasks and hosts, respectively. They do not directly configure a five-second delay between authentication attempts. If this interval needs to be reproduced, a timing mechanism compatible with the Medusa version and the selected module must be used.

## 4. Final Considerations

This laboratory provided practical insight into how brute force attacks work and how the Medusa tool can be used to assess authentication mechanisms across different network services.

The tests performed against FTP, HTTP, and SMB demonstrated how automated authentication attempts, combined with username and password lists, can be used to identify potential weaknesses in access control mechanisms.

The use of Enum4linux also highlighted the importance of reconnaissance and enumeration during security assessments, since information exposed by network services can help identify users and evaluate the exposure of certain resources.

From an information security perspective, this exercise reinforces the need to adopt good security practices, such as:

- Using strong, complex, and unique passwords.
- Blocking or limiting consecutive authentication attempts.
- Implementing protection mechanisms against automated attacks.
- Monitoring and logging failed authentication attempts.
- Restricting access to network services according to operational requirements.
- Disabling unnecessary services and applying security updates.
- Implementing Multi-Factor Authentication (MFA) whenever available.

In conclusion, using tools such as Medusa and Enum4linux in controlled and authorized environments is an important learning practice in Information Security. These tools provide practical knowledge of techniques used in offensive security assessments and help identify the measures required to strengthen authentication mechanisms and protect computer systems.
