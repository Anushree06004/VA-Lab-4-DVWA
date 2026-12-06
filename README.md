<img width="757" height="718" alt="Screenshot 2026-12-06 155406" src="https://github.com/user-attachments/assets/982b75a7-d256-4c5e-8146-eb0fd2ca1860" /># Vulnerability Assessment Lab 4 – DVWA

## 1. Introduction
Identifying and demonstrating common web application vulnerabilities using **Damn Vulnerable Web Application (DVWA)**. DVWA is an intentionally vulnerable web application designed for cybersecurity education and practical penetration testing.
The activities were conducted using Kali Linux, a local DVWA installation, and Burp Suite for HTTP request analysis.

---

## 2. Environment Setup

###  Installing and Configuring DVWA
<img width="885" height="808" alt="Screenshot 2026-12-06 160329" src="https://github.com/user-attachments/assets/533104e9-32da-437f-ac49-6d952e33ee65" />

DVWA was downloaded from its official GitHub repository and configured on the Kali Linux environment.
The application was moved into the Apache web server directory so that it could be accessed through the local web browser.
The configuration file was prepared, and the Apache and MariaDB services were started.
The service status was checked to ensure that both services were active before proceeding with the vulnerability assessment.

### Commands and Actions Performed

- Cloned the DVWA repository from GitHub.
- Entered the DVWA directory.
- Configured the application settings.
- Moved the DVWA directory into the Apache web directory.
- Started Apache and MariaDB.
- Verified that both services were running.

### Findings

The setup was successful, and both Apache and MariaDB were reported as active.

The DVWA application was accessible through the local web server. The DVWA security status page showed that PHP and MySQL/MariaDB components were installed and available.

However, the configuration page also displayed several settings that were not fully configured, including:
<img width="777" height="733" alt="Screenshot 2026-12-06 160454" src="https://github.com/user-attachments/assets/dbf292a3-4385-4430-ac45-4dc5d2721672" />


- `mod_rewrite` was not enabled.
- The API vendor files were not installed.
- The CAPTCHA key was missing.
- The upload and configuration directories were not writable.
- `allow_url_include` was enabled.

These findings indicate that the application environment was functional but contained configuration limitations and potentially risky settings.

Enabling URL inclusion can increase the risk of file inclusion vulnerabilities if user-controlled input is not properly validated.

---

## 1. Brute Force Attack

### Activity 1: Brute Force Authentication Testing
<img width="771" height="385" alt="Screenshot 2026-12-06 160629" src="https://github.com/user-attachments/assets/8e54b94e-af47-4ce7-a379-ef592cfbf247" />
<img width="1294" height="327" alt="Screenshot 2026-12-06 160745" src="https://github.com/user-attachments/assets/b8eb42b2-cbf3-4668-9782-3616d01e87bc" />

A brute force attack was performed against the DVWA login functionality.
The objective was to demonstrate how an attacker could attempt multiple password combinations to identify valid authentication credentials.
The login page was accessed, and automated password guessing was performed against the account in the controlled DVWA environment.
The authentication responses were examined to determine whether a valid password could be identified.

### Findings
The testing demonstrated that password guessing could successfully authenticate to the application.
<img width="861" height="706" alt="Screenshot 2026-12-06 160852" src="https://github.com/user-attachments/assets/e59ce123-ea46-48b5-8e87-979ad197232a" />
<img width="1152" height="550" alt="Screenshot 2026-12-06 160931" src="https://github.com/user-attachments/assets/c9edaeb2-17c5-4e2c-bbb2-d31c7d015b54" />

This indicates that the tested login mechanism allowed a password guess to succeed.
This demonstrates the security risks of weak passwords and insufficient login protection.
If a real application does not implement effective rate limiting, account lockout, or additional authentication controls, attackers may repeatedly attempt passwords until valid credentials are discovered.

### Security Implications

- Unauthorized access may occur through password guessing.
- Weak passwords can be discovered through repeated attempts.
- Lack of rate limiting increases the feasibility of automated attacks.
- Successful authentication may expose restricted application functionality.

---

## 2. Command Injection

### Activity 2: Command Injection Testing
<img width="1093" height="718" alt="Screenshot 2026-12-06 161108" src="https://github.com/user-attachments/assets/756f3ee5-d5e7-4c72-b481-51ef4db8641d" />

Command injection was tested using the DVWA Command Injection module.
The application provides a functionality that allows users to enter an IP address and perform a ping operation.
The initial test involved entering a normal IP address to observe the expected ping response.

Next, additional command syntax was introduced into the input to determine whether the application would execute commands beyond the intended ping operation.
<img width="1132" height="601" alt="Screenshot 2026-12-06 161149" src="https://github.com/user-attachments/assets/e373aa66-4baa-4b72-a33e-e5fad891673c" />

The resulting output was examined to identify whether the server executed the additional command.

### Findings

The screenshot demonstrated that the application accepted an input containing an additional command.
The ping operation executed successfully, and the output also displayed Linux system information generated by the additional command.
The returned information included details about the operating system and kernel environment.
This confirms that the application was vulnerable to command injection in the tested configuration.
The vulnerability occurred because user-controlled input was passed into a system command without sufficient validation or safe command handling.

### Security Implications

Command injection may allow an attacker to:

- Execute unintended operating system commands.
- Retrieve information about the server environment.
- Access files permitted to the web server account.
- Potentially compromise the server if excessive privileges are available.

---

## 3. Cross-Site Request Forgery (CSRF)

### Activity 3: Cross-Site Request Forgery Testing

The CSRF vulnerability was examined using the DVWA password-changing functionality.The application provides a form that allows a user to change an account password.
During the test, the password-changing request was examined to understand how the application processed the submitted action. The screenshot showed a password change operation being completed successfully.

### Findings

The application displayed the message:

<img width="1147" height="793" alt="Screenshot 2026-12-06 161300" src="https://github.com/user-attachments/assets/27d876ff-f1c6-4f51-afe0-148fbcf47181" />

This demonstrated that the password-changing action could be performed through the tested request.
The activity illustrates the security risk of applications that process sensitive state-changing requests without sufficient CSRF protection.
If a victim is authenticated to a vulnerable application and visits a malicious website, the website may attempt to cause the victim's browser to submit an unwanted request using the existing authenticated session.
The successful password change alone does not prove that a cross-origin attack was completed. However, it demonstrates the state-changing functionality that requires appropriate CSRF protections.

### Security Implications

- An authenticated user may be tricked into performing unwanted actions.
- Account settings may be changed without the user's intended interaction.
- Sensitive operations may be abused if requests are not properly protected.

---

## 4. File Inclusion

### Activity 4: File Inclusion Vulnerability Testing
<img width="1153" height="699" alt="Screenshot 2026-12-06 161537" src="https://github.com/user-attachments/assets/b2754dd3-f508-42ff-8480-f69052e06c2e" /> an attack that allows an attacker to include a file on the web server through a php script. This vulnerability arises when a web application lets the client submit input into files or upload files to the server. A file include vulnerability is distinct from a generic Directory Traversal Attack, in that directory traversal is a way of gaining unauthorized file system access, and a file inclusion vulnerability subverts how an application loads code for execution. Successful exploitation of a file include vulnerability will result in remote code execution on the web server that runs the affected web application.

The File Inclusion module was used to investigate whether the application could load files based on user-controlled parameters.
The page parameter was examined because it determines which page or file the application attempts to display.

The application configuration initially displayed a warning indicating that the PHP setting `allow_url_include` was disabled.
A file inclusion test was then performed by modifying the page parameter with a path traversal-style value intended to access a local system file.
This means we can access sensitive information without authorization, which poses a serious security risk.

The resulting application response was observed.
<img width="1918" height="298" alt="Screenshot 2026-12-06 162443" src="https://github.com/user-attachments/assets/4433274f-1d2c-4ad9-8b95-b42f4c5f76ad" />

When I tried to access /etc/passwd, it displayed all user information, confirming the presence of a Local File Inclusion (LFI) vulnerability.

### Security Implications

If a file inclusion vulnerability is present, attackers may potentially:

- Access unintended local files.
- Disclose sensitive application configuration.
- Retrieve information about the operating system.
- In some configurations, execute unintended code.

---

## 5. Weak Session ID

### Activity 5: Session ID Randomness Analysis

The Weak Session ID module was used to investigate the randomness of session-related values generated by DVWA.
The application provided a Generate button that produced a new cookie value.

Each time the button was clicked, the `dvwaSession` cookie received a new value.
<img width="1096" height="589" alt="Screenshot 2026-12-06 170117" src="https://github.com/user-attachments/assets/f8f68c1c-7eaf-47d9-8df0-61eda3515052" />

The cookie generation behaviour was examined using browser developer tools and Burp Suite.

Burp Suite was then used to capture HTTP traffic and analyse the generated values with its Sequencer functionality.
<img width="1594" height="567" alt="Screenshot 2026-12-06 154605" src="https://github.com/user-attachments/assets/d10af5a8-f150-4543-87a7-a331ebdfb815" />
<img width="1278" height="799" alt="Screenshot 2026-12-06 155046" src="https://github.com/user-attachments/assets/72e6c184-5f33-478e-a8b1-8d3e75365d33" />
dvwa Session’s first value was ‘1’, then ‘2’,then ’3’. The next one will be ‘4’. There is no randomness, the values are easily predictable.
The purpose of the analysis was to determine whether the generated values exhibited sufficient randomness and unpredictability.


### Findings
<img width="757" height="718" alt="Screenshot 2026-12-06 155406" src="https://github.com/user-attachments/assets/bc8d0103-f128-474d-8d42-d4d1d461a071" />

The screenshots showed that the session-related cookie changed whenever the Generate button was clicked.
This confirmed that the application generated new values during the test.
However, changing values alone does not guarantee that a session identifier is secure. Session tokens must also be sufficiently unpredictable and resistant to guessing.

The Burp Suite Sequencer screenshot showed the following results:
- Approximately 530 tokens were captured.
- No analysis errors were reported.
- The overall randomness quality was classified as extremely poor.
- The effective entropy was estimated as 0 bits at the 1% significance level.
- Character-level analysis was not performed because the sample size was considered too small relative to the character set.

These results indicate that the captured sample exhibited serious randomness concerns.
The estimated zero effective entropy is a statistical result for the analysed sample and does not necessarily mean that every possible token has literally zero entropy.
The limited sample size also means that further testing would be necessary to validate the generator's behaviour.

### Security Implications

Weak session identifiers may allow attackers to predict or guess valid tokens.
If an attacker obtains a valid session identifier, session hijacking may allow unauthorized access to another user's authenticated session.

Potential consequences include:
- Unauthorized account access.
- Session impersonation.
- Exposure of sensitive application information.
- Unauthorized actions performed using a victim's session.


---

## 8. Summary of Findings

| Activity | Vulnerability | Finding |
|---|---|---|
| Environment Setup | Configuration weaknesses | DVWA was operational, but several configuration limitations and risky settings were observed. |
| Brute Force | Weak authentication protection | Password guessing successfully reached the protected admin area. |
| Command Injection | OS command execution | Additional command input was executed, revealing Linux system information. |
| CSRF | Unprotected state-changing action | Password change succeeded. |
| File Inclusion | User-controlled file parameter | File inclusion testing was attempted, but successful file disclosure was not clearly demonstrated. |
| Weak Session ID | Poor randomness | Burp Sequencer classified the sample's randomness as extremely poor and estimated zero effective entropy at the 1% significance level. |

---

## 9. Overall Conclusion

The activities demonstrated how weak authentication protection, unsafe operating system command execution, insufficient request protection, potentially unsafe file handling, and poor randomness can affect application security. The brute force activity demonstrated successful authentication through password guessing, while the command injection activity confirmed that additional operating system commands could be executed through user-controlled input. The CSRF activity demonstrated a successful password-changing operation and highlighted the importance of protecting sensitive state-changing requests. File inclusion testing revealed configuration restrictions, although successful file disclosure was not confirmed by the available evidence.The Weak Session ID activity showed that the captured session-related values received an extremely poor randomness assessment from Burp Suite Sequencer.
Overall, the lab highlighted the importance of secure coding practices, input validation, strong authentication, secure session management, and proper server configuration.
Testing in a controlled environment helps identify these weaknesses before they can be exploited against real systems.

---


