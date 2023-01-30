# Deliverable Statement
The purpose of this sprint is to create the third ethical hacking target. At the end of this sprint, the target will be fully functional and include build documentation, a penetration test report, an OVA of the target, and a video demonstrating the target's vulnerabilities and how to exploit them.

# Objectives
Key objectives for the sprint include:
* Creating a working target that can be exploited by students taking the Ethical Hacking and Penetration Testing I class.
* Creating an OVA that allows any number of students to exploit the target.
* Finding and implementing both a foothold and a method of privilege escalation.
* Creating a penetration test report which details how to exploit the target.
* Compile a build document that contains specific notes on how to create this target from scratch.

# Discrete Tasks
Discrete tasks can be found in the [Target 3 Project](https://github.com/users/Jason-Quiroga/projects/8/views/1)  

# The Target
## Foothold
- Remote code execution on an apache web server [Exploit](https://www.exploit-db.com/exploits/50512) or [Exploit 2](https://www.exploit-db.com/exploits/50406) and [CVE-2021-41773](https://nvd.nist.gov/vuln/detail/CVE-2021-41773)
- Anonymous allowed FTP server which has an admin account login for qdPM (Project Management PHP App). That login can be used for [CVE-2020-7246](https://nvd.nist.gov/vuln/detail/CVE-2020-7246), and the exploit can be found [here](https://www.exploit-db.com/exploits/50944).
## Privilege Escalation
- Entire `/etc` directory can be read, including `/etc/shadow`. The student can then crack the password using hashcat.
- Alternatively, the entire `/etc` directory can read _and_ edited, meaning the student can either crack the password for the associated root user _or_ they can create their own root user.