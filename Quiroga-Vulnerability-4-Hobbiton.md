# Deliverable Statement
This fourth target is a continuation of the service capstone for Champlain College's Ethical Hacking and Penetration Testing course. This target will be windows-based, and will require the student to achieve an initial foothold on the system, then elevating their privileges to gain root access. The culmination of this sprint will produce a target to be used in the Ethical Hacking class, and will include build documentation of how the target was created, as well as a Penetration Test report on how the student can exploit the target, and an OVA of the finished box. The foothold for this system uses a webapp called "Easy Chat Server", which can be exploited to access user credentials. The privilege escalation involves using Iperius Backup, which has a flaw that can allow a user to gain a System level command prompt.
# Objectives
- Create a fully-functional and exploitable target
- Document the creation process in a Build Document
- Explain the process of exploitation through a Penetration Test Report
# Discrete Tasks
- Choose an OS to use: Windows
- Download and configure the OS
- Enable networking
- Configure the system to include a point of initial foothold for the student
- Configure the system to allow for a point of privilege escalation
- Create an OVA of the finished target
# Foothold
- [EFS Easy Chat Server 3.1 - Password Disclosure](https://www.exploit-db.com/exploits/42153) - Can be used to disclose ANY user's password, so we can have a normal user that reuses their password on the actual system. Will probably have to use RDP to login to the system instead of SSH.
# Privesc
- [Iperius Backup 6.1.0 - Privilege Escalation](https://www.exploit-db.com/exploits/46863) - No associated CVE, but is manually done and allows the user to run a netcat session to gain a reverse shell on their attacking system. This shell will be either the Administrator or System user.
# Documentation
* [Hobbiton Build Documentation](https://docs.google.com/document/d/1ieUY1CQVjF3ixEQepAYArTaM1K9IN6LFzxuJg4poQyA/edit?usp=sharing)
* [Pentest Report](https://docs.google.com/document/d/1q-9xHH9PW8OUdUC2zXGG7fKYvn6oBqInxMKqgL3V9Xs/edit?usp=sharing)
* [Hobbiton Demo Video](https://drive.google.com/file/d/1EKjpvTqsBM7qqFlDcviar7DtPHP6GJu0/view?usp=sharing)
* [Hobbiton OVA](https://drive.google.com/file/d/1VvSGAIwKsG9QK0w5T3Gdff24z5rO2U7M/view?usp=sharing)