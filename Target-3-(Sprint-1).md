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
# References
References can be found listed at the bottom of both the Penetration Test Report and the Build Documentation. References for those documents can also be found on the Master References Page located [here](https://docs.google.com/document/d/1UZIUHlMET8wX54lyD77Ml9SRKI_cTogadOptTpgK2Wc/edit?usp=sharing).
# GitHub Kanban Board
The Kanban board for this project can be found [here](https://github.com/users/Jason-Quiroga/projects/8/views/1).
# The Target
## Foothold
- Remote code execution on an apache web server using [this exploit](https://www.rapid7.com/db/modules/exploit/multi/http/apache_normalize_path_rce/) explained by Rapid7 pertaining to [CVE-2021-41773](https://nvd.nist.gov/vuln/detail/CVE-2021-41773).
## Privilege Escalation
- `/etc/shadow` and `/etc/passwd` are read writable for all users. This can allow for manipulation of users, and the creation of sudo users without needing root permissions.
# Target 3 Documentation
- [Target Development Documentation - Isengard](https://docs.google.com/document/d/1_vbKUa1W7JTXHowDeRCdDzGbQQa560OUKQmktB9zIEo/edit?usp=sharing)
- [Penetration Test Report - Isengard](https://docs.google.com/document/d/1h7cQV2zwIGDXco4zJzrZUlHT3iMq8GOBqiW2QNgUkAU/edit?usp=sharing)
- [Isengard Demo Video](https://drive.google.com/file/d/1W2HhiXTa9GylbrYmHVis9W1_wFpdAm3c/view?usp=sharing)
- [Isengard OVA](https://drive.google.com/file/d/1gMEMKExf0IWAakNMQIhTYyejhapVgUhK/view?usp=sharing)