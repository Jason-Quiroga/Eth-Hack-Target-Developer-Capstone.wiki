# Capstone Implementation Weekly Reflection
## Sprint 1
### Week 1
> 1/20/23   

This week mainly consisted of getting back into the swing of things. Our capstone class met initially on the first day to discuss what our plans were for this first semester, and to talk about what was required in each of these four sprints. Meetings were scheduled with Joe for the next three weeks, and Github was updated to properly display the sprints.
### Week 2
> 1/29/23   

This was the meeting week. I met with Joe and discussed what this Sprint would consist of, as well as ideas for target footholds and privesc. The notes on this meeting can be found in the Target 3 kanban board under the task "Kickoff Meeting". I also scheduled a meeting with Devin and Mike during this time, but had to be rescheduled to Week 3. Next sprint will be filled with work to complete this target.
### Week 3

This week was a spillover week for meetings and involved some getting started on the first target. I will admit that it's been slow going this sprint, mainly due to the fact that I'm trying to adjust to my schedule and figure out when meeting times work best with which teachers, as well as time to do my work. As for this week, I finally was able to meet with Devin and Mike. In the meeting, Devin said that he wanted two of our boxes to include: SQLi and a windows machine. This sprint I decided to just do a normal linux box due to time constraints. For my foothold, I plan on either having an Apache server that can be exploited through remote code execution, or an FTP server that has a login for qdPM, which is a project management PHP app and can be exploited to allow for remote code execution. The privilege escalation will either be the entire `/etc` directory readable and the student would have to crack the root password with hashcat, or the entire `/etc` directory is read _and_ writable, so the student can either crack the password _or_ create their own root user manually. Next week will be wrapping up the completion of this target.
### Week 4

This week flew by quickly and was a bit rushed. I started work on the VM and decided to start with a Centos7 OS that hosts a qdPM webapp. After spending many hours trying to troubleshoot why the exploits that I found were not working, I decided to cut my losses and start again with a new foothold. I found an exploit with Apache 2.4.49 that allows for remote code execution and went to work on that. After successfully getting that to work, I then set to work on my Privesc, which also showed some problems. Apparently, making the _entire_ `/etc` directory caused the system to have an exorbitant amount of issues. Who would have known!? I ended up just making `/etc/shadow` and `/etc/passwd` read/writable to all users, which fixed all of the major issues that arose. Although this sprint did not go how I intended, I still stand by the work that I managed to get done.

## Sprint 2
### Week 1
This week was very productive in a managerial-sense. I met with both Devin and Joe to discuss this target, and Devin gave me the go-ahead with my initial idea. I'm planning on doing a windows box with a password-reuse vulnerability for the foothold using an exploit with Easy Chat Server. Then, the attacker can escalate their privileges through Iperius Backup, which will allow them to get a shell as either System or Administrator. I updated a few tasks in my Kanban Board, and added some minor tasks as well. Next week, I will begin work on setting up the VM, as I've never set up a windows VM before.

### Week 2
This week I got to work on my environment. I created a windows VM and provisioned it so that it successfully works on my Range network. I was initially a bit hesitant about doing a windows environment, as I've never done one before. However, I was able to create it without much issue. Next week will be implementing EasyChat and Iperius Backup, and finish off my VM and documentation.

### Week 3
This was the final week to work on this target, and I was successfully able to complete it, and this target went very well in my opinion. I started work on this project earlier than I did the previous, and that gave me more time to iron out kinks and work through any issues that I had. The biggest challenge I faced was actually Windows Defender and having it do its job too well. I spent almost two hours trying different methods of disabling it, but only finally got it working after modifying the registry and adding a few options to disable it. Overall, though, I'm very proud of this target and what I accomplished. To take this target, it isn't just about running a script and having the computer do it for you - with the Iperius vulnerability, you actually have to create files and do the exploiting yourself, which I thought was pretty cool and unique.

## Sprint 3
### Week 1
This was the first week for the target, and in it, Mike and I discussed what we were going to do with Devin. He had previously mentioned that he wanted us to do a target involving SQLi this semester, so I decided to do that this sprint. After that was Spring Break, which admittedly not much happened because I didn't have my computer with me to do work.

### Week 2
This week was mostly housekeeping and catching up on assignments. Joe forgot to post the modules for this sprint, so I ended up having to complete two weeks worth of assignments this week. I also started researching SQLi vulnerabilities for Linux machines, and for any other sort of fun privilege escalation exploits I could find. I continued work on my Kanban board for this sprint and updating those, as well as updating the Wiki to allow for better readability of my section.

### Week 3
This week was the last week, so it obviously required completing the whole box and all of the tasks. I did just that, and did not run into too many problems. I'd say my biggest problem was actually editing the PHP code of the webapp, as I was not too well versed in php code. However, I was able to do it and gained some knowledge of that by doing so. Overall, I'm happy with how this target came out and wouldn't change anything. The other thing that might have some valid criticism to it is that I didn't include a very SQLi heavy exploit, but I'm still happy with what I did.

## Sprint 4
### Week 1
This week mainly consisted of meetings, planning, and Wiki updates. I met with Mike and Devin to discuss our previous target and what are plans are for this one. Since it's our last and we did the two footholds that Devin asked of us, he's letting us finish off this capstone with any kind of box we want. Because of this, I'm most likely going to do a Linux box, as that's what I'm most comfortable with. I also created a new wiki page for Target 6. Next week is capstone symposium, so my plan is to work on my poster for that and start work on this target.

### Week 2
This week I finally finished creating the poster for the capstone symposium. I sent it off to the event center to print, and picked it up shortly after. Week three will involve starting and finishing the target.

### Week 3
Overall this sprint was a bit rushed, as it was the last one and coincided with when the capstone symposium was. I think it's a fun target to try and break into, but it's really not that complicated. If I had maybe a week more, I might have added something additional or chosen a different foothold / privsec, but with the time I was given, I'm happy with it.