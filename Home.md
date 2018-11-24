User: Alexa, launch Scrum Master?

- Hey guys. Here I am, Alexa, your Scrum Master. What's your project?
  <say existing project name to load project or say other to make new project>

      IF PROJECTNAME RECOGNISED
      - So you want to work on project_name. 
      - If no sprint currently running -> set up sprint
      - Else: I think it's time for a stand up meeting. -> stand up meeting
      ELSE
      - -> set up project

SET UP PROJECT

      - Please confirm the name of the project.
              - Wow, that's a great name! 
              - (If name already a project, check if they want to load project)
      - So I'm the team master. But who are my subjects? How many of you are there?
      - Great. Who's the first/second/third/etc. follower? 
      - And when is projectName due 
              - Okay. projectDeadline is now in my diary as the deadline.
      - Please tell me a nice user story.
              - Cool. 

SET UP NEXT SPRINT

      - Which user stories?
            - Who will implement this story?
      - How long is this sprint?
      - Good luck, team.

STAND UP MEETING

      - Good morning, team!Is member1,..., memberN here?
      - Great, everyone's here! / Shame on memberX. Please pass on my shame to them.
               - If this is the 3rd time memberX is late: "It is the third time they have been late or absent."

      - The sprint ends in (currentSprintEnd - currentDayInSprint) days.
      - You have numberOfTasksLeft tasks to do in this sprint. Feeling confident?

      - What did member1, ..., memberN do yesterday?
      - Member1, ..., MemberN, what are you going to do today?
      - What are the blockers facing you guys?

      - MemberX, I notice that you have no tasks on your task list. Well done / care to explain?
