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