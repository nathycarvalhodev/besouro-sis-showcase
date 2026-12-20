[Português](README.md) | [English](README.en.md)

<div align="center">

# 🪲 Besouro SIS

### Educational, business and people management in one place

![Screenshot of the system](print.png)


<p>
  <img src="https://img.shields.io/badge/React-18-2563eb?style=for-the-badge&logo=react&logoColor=white" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5-7c3aed?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5" />
  <img src="https://img.shields.io/badge/Vite-5-6d28d9?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-0ea5e9?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3" />
</p>

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-database-1d4ed8?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/API-REST-7c3aed?style=flat-square" alt="REST API" />
  <img src="https://img.shields.io/badge/48-pages-2563eb?style=flat-square" alt="48 pages" />
  <img src="https://img.shields.io/badge/status-public_demo-7c3aed?style=flat-square" alt="Public demo" />
</p>

**[▶️ Try the demo](https://nathycarvalhodev.github.io/besouro-sis/)**

*Made by Nathália Carvalho, software engineer and fullstack developer and Biology teacher.*

</div>

---

<a id="how-to-read"></a>

## 📖 How to read this manual

I wrote this README as a real manual, not as a quick page.
If you are short on time, read only the first part and click the demo.
If you want to understand the whole system, follow the order of the sections.
I explain what it is, who it is for, what problem it solves and how each area works.
I also show the most important flows step by step, the way a person uses them.
Along the way, there is a gallery of screens with captions, so you can see before you try.
After the flows, I describe the results and the impact, without inventing any numbers.
At the end, I describe the stack, the architecture and my role in the project, without embellishment.

| If you are... | Start here |
| --- | --- |
| A recruiter | What it is, the map of areas and my role in the project |
| A social project coordinator | The problem, the educational area and the step by step flows |
| A facilitator | The facilitator area and the attendance flow |
| Someone from HR | The HR area and the map of profiles |
| A developer | Stack, architecture and how to test |

---

<a id="table-of-contents"></a>

## 📑 Table of contents

1. [How to read this manual](#how-to-read)
2. [What Besouro SIS is](#what-it-is)
3. [Map of areas by profile](#map-of-areas)
4. [Gallery of screens](#gallery-of-screens)
5. [Educational area in detail](#educational-area)
6. [Business area in detail](#business-area)
7. [Facilitator area in detail](#facilitator-area)
8. [HR area in detail](#hr-area)
9. [Public pages in detail](#public-pages)
10. [Tickets, manual and video lessons](#tickets-manual-video-lessons)
11. [Step by step flows](#flows)
12. [Results and impact](#results-and-impact)
13. [Stack I used](#stack)
14. [My role in the project](#my-role)
15. [How to test](#how-to-test)
16. [Honest notes](#notes)

---

<a id="what-it-is"></a>

## 🌱 What Besouro SIS is

Besouro SIS is a management system designed for a social development agency.
It brings together, in one place, three worlds that usually live apart.
The first world is the educational one, with courses, classes, enrollments and certificates.
The second world is the business one, with clients, holdings, branches and contracts.
The third world is the people one, with team members, roles, departments and permissions.
In addition, there is the facilitator area, for the person who is in the classroom.
And there are the public pages, which students access without needing to log in.

In practice, the idea is simple to explain and hard to do well.
A class is born inside a project, linked to a course and to a client.
The student signs up through a public link, without the team typing everything by hand.
The team follows attendance, surveys and satisfaction along the way.
At the end, the system helps close the cycle with a final result and a certificate.
All of this with reports to account to whoever funded the project.

I like to sum it up like this: Besouro SIS follows the entire life of a class.
It is not just a list of students, nor just a pretty form.
It keeps the complete history, from pre-enrollment to the final result.
And it does this while respecting who can see what, according to the access profile.

### Who it was made for

| Profile | What this person does in the system |
| --- | --- |
| Educational coordination | Creates projects, courses and classes, follows enrollments and reports |
| Administrative team | Organizes students, forms, certificates and auditing |
| Facilitator | Sees their classes, records attendance and answers student questions |
| HR | Registers people, roles and departments, and controls permissions |
| Business management | Follows clients, holdings, branches and contracts |
| Student | Signs up and answers surveys through public links |
| Client or funder | Receives reports and evidence of how the project is progressing |

### The problem it solves

Anyone who has worked with a social project knows this scene by heart.
Enrollment arrives through a loose form, attendance stays in a spreadsheet.
The satisfaction survey stays in another link, forgotten in a folder.
The certificate is assembled by hand, one by one, in the rush at the end of the course.
And when the funder asks for the report, the hunt for files begins.
Each person on the team keeps a piece of the information in a different place.
In the end, nobody is sure which number is the right number.

Besouro SIS was made to end that hunt.
Information is born only once and is reused on every screen.
The student who signs up already appears on the class list.
The attendance recorded by the facilitator already feeds the report.
The answered survey already becomes a chart on the class dashboard.
That way, the team spends less time copying data and more time caring for people.
And accountability stops being a scare at the end of the project.

> 💡 **The central idea:** each class has a complete cycle inside the system.
> There are 7 areas that tell the story of the class, from beginning to end.
> I detail this cycle further below, because it is the heart of the project.

---

<a id="map-of-areas"></a>

## 🗺️ Map of areas by profile

The system has 48 pages, organized in modules with their own menu.
Each profile logs in and sees only what makes sense for their work.
This keeps the screen cleaner and protects sensitive student and team data.

| Area | Who uses it | What they find there |
| --- | --- | --- |
| 🎓 Educational | Coordination and administration | Dashboard, projects, courses, classes, enrollments, forms, certificates, reports and auditing |
| 🏢 Business | Management and sales | Holding, clients, branches and contracts |
| 🧑‍🏫 Facilitator | Who teaches | Dashboard, agenda, my classes, attendance, students, announcements, questions and surveys |
| 👥 HR | Human resources | People, roles, departments and access permissions |
| 🌐 Public | Student without login | Enrollment, entry survey, satisfaction, exit and brand record |
| 🎫 Tickets | The whole team | Requests, questions and demands on a Kanban board |
| 📚 Support | The whole team | Online manual, video lessons and password change |

### How navigation works

When they log in, the person lands in the module for their profile.
A module selector lets them switch areas when the profile has access.
Global search helps find a class, student or client without hunting through the menu.
The page path appears at the top, so nobody gets lost.
There is also a guided tour for people who are just arriving.
And there is the no permission page, which calmly explains when something is blocked.
No dry error screen throwing the person out without an explanation.

---

<a id="gallery-of-screens"></a>

## 🖼️ Gallery of screens

Before going into the detail of each area, it is worth seeing the system with your own eyes.
The images below are from the public demo, with sample data.
No real name, document or contact appears in any of them.
Notice how each module has its own color and menu.
This helps the person know where they are without having to think too much.
The order of the figures follows the order of use: arriving, seeing, organizing and caring for people.

### Figure 1: the front door

![Home screen of Besouro SIS, with a welcome message and a button to access the system](inicio.png)

*The home screen presents the system and invites you in. It is the first impression for whoever arrives, so it is direct: one sentence about the purpose and a clear button to access it.*

### Figure 2: the educational dashboard

![Educational dashboard of Besouro SIS, with indicator cards and recent classes](print.png)

*The educational dashboard sums up the coordination team's day in cards: classes, projects, enrollments and certification. Right below, the recent classes show where the operation is happening now. It is the same image that opens this manual, here with an explanation of what to look at.*

### Figure 3: classes as cards

![Class management screen of Besouro SIS, with search, filters and sample class cards](turmas.png)

*In class management, each class becomes a card with project, date, place and status. Search and filters at the top help find a specific class without scrolling through the whole list. The view class button leads straight to the complete cycle of that class.*

### Figure 4: consolidated enrollments

![Enrollments screen of Besouro SIS, with filters by project and class and a list of sample students](matriculas.png)

*The enrollments screen brings together students from all projects in a single view, with filters by project, class and classification. The cards at the top sum up students, enrollments, projects and classes. This is also where the team imports a spreadsheet when the data already exists outside the system.*

### Figure 5: people and permissions in HR

![People management screen of Besouro SIS, in the HR module, with a list of sample team members](pessoas.png)

*In the HR module, people management lists the team with status, department and role. This is where HR invites a new person and defines what they can see. Notice that the menu changes completely: whoever is in HR does not get lost among the classroom screens.*

> 💡 **How to read the gallery:** the five screens tell the story of the system.
> The person arrives through the home screen, coordination sees through the dashboard.
> Classes and enrollments organize the educational work.
> And HR takes care of who has access to each part of this story.

---

<a id="educational-area"></a>

## 🎓 Educational area in detail

This is the most complete area of the system and the one I most like to show.
This is where coordination sees the whole project without opening a spreadsheet.

### Educational dashboard

The dashboard opens with the numbers that matter day to day.
Active projects, classes in progress, enrolled students and pending items.
The indicator cards use a smooth animation to draw the right eye.
The charts show distribution and progress, without needing to export anything.
The idea is for coordination to glance and know where they need to act today.

### Projects

Each project holds its classes, its client and its period.
The project list lets you create, search and open the detail of each one.
Inside the project there is its own dashboard, with a demographic profile.
This profile helps tell the funder who was served.
Age, territory and other readings appear in a visual and simple way.
It is also in the project that team requests connect to tickets.

### Courses

The course registry organizes name, workload hours and description.
A course can have several classes, in different cities and periods.
That way, the team does not register the same information every time.
When the course changes, the change applies to the next classes.

### Classes and the cycle of 7 areas

The class is the central unit of Besouro SIS.
Creating a class is a guided step by step, in short stages.
The person enters course, project, facilitator, dates and place.
After it is created, the class gets its profile page and its 7 areas.
Each area represents a phase in the life of that class.

| Area | Phase of the class | What happens there |
| --- | --- | --- |
| 1. Pre-enrollment | Before class | Public enrollment form and list of interested people |
| 2. Entry survey | Beginning | Socioeconomic questionnaire and profile of who arrived |
| 3. Attendance | During | Attendance per lesson, with spreadsheet import when needed |
| 4. Satisfaction | During and at the end | Satisfaction survey with a response dashboard |
| 5. Consulting | During | Consulting follow-up and its records |
| 6. Exit survey | End | How the student leaves, compared with how they entered |
| 7. Final result | Closing | Summary of the cycle, impact analysis and evidence |

In addition to the 7 areas, the class has lesson management.
It also has the brand record, which registers the identity of the project.
Each area has its indicators at the top and its own actions.
You can view responses on a board, filter by classification and import a spreadsheet.
Importing a spreadsheet was a real request from the operation, and I took it seriously.
When the team already has the data in a spreadsheet, they upload the file and that is it.
The system reads it, organizes it and shows the result on the area screen.

### Enrollments and student management

The enrollments screen shows who entered, who is active and who left.
Clicking a student opens a side drawer with their complete record.
There you see personal data, class, attendance and history.
The student history brings together their trajectory across the whole system.
Student management lets you search, filter and correct a registration.
All without leaving the screen and without losing the context of the list.

### Enrollment forms

Not every project asks the same questions at enrollment.
That is why the system has a dynamic form builder.
The team assembles the questions, chooses the type of each field and publishes.
You can create a conditional rule, like: if they answered yes, show this question.
The published form becomes the public link for the class.
Responses land straight in the pre-enrollment area, already organized.

### Certificates

The certificate template is configured once and reused.
The team adjusts the template and generates the class certificates at closing.
This ends the manual work of assembling one file per student.
The certificate comes out standardized, with the identity of the project.

### Reports and auditing

The reports area brings together the readings coordination needs to deliver.
There is a student report, an institutional report and dashboards per class.
Data can be exported to a spreadsheet when someone asks for the file.
Auditing records access and important actions in the system.
That way, if something changes, you can know who did it and when.
This brings safety for the team and confidence for the funder.

---

<a id="business-area"></a>

## 🏢 Business area in detail

A social project also has a contract, a client and bills to settle.
The business area takes care of this part without mixing it with the classroom.

| Screen | What it is for |
| --- | --- |
| Holding | Groups companies from the same group and organizes the overview |
| Clients | Registry of clients who fund or hire the projects |
| Branches | Units of each client, with their own data |
| Contracts | Contracts linked to clients, with controlled creation, editing and deletion |

The indicator cards at the top show a summary of the operation.
Creating and editing a contract happens in its own window, without losing the list.
Deleting asks for confirmation, so nobody deletes anything by accident.
This area talks to the educational area through the project.
A project knows which client and which contract it was born from.
When it is time for the report, this connection makes all the difference.

---

<a id="facilitator-area"></a>

## 🧑‍🏫 Facilitator area in detail

The facilitator is the person who is with the student every week.
Their area was designed to be fast, because they have little time.
They log in and see only their classes, no giant menu.

| Screen | What it is for |
| --- | --- |
| Dashboard | Summary of classes, upcoming lessons and pending items |
| Agenda | Appointments and scheduled lessons |
| My classes | List of classes under their responsibility |
| Class overview | Quick dashboard for the chosen class |
| Attendance | Recording attendance lesson by lesson |
| Students | List of students with a profile for each one |
| Announcements | Notices for the classes |
| Question box | Questions sent by students |
| Surveys | Class surveys to follow and share |
| My profile | Personal data and photo |

Clicking a student opens their profile in a window over the screen.
That way the facilitator checks without losing the attendance list.
The question box brings closer the shy student, who does not ask out loud.
I am a teacher and I know the value of that in a real classroom.

---

<a id="hr-area"></a>

## 👥 HR area in detail

The HR area takes care of the people who make the system work.
It is simple on purpose, because HR needs clarity, not embellishment.

| Screen | What it is for |
| --- | --- |
| People | Team registry, with an invitation for a new user |
| Roles | Roles in the organization, with creation and editing |
| Departments | Departments and areas of the organization |
| My profile | Data of the logged in person themselves |

When inviting someone, HR already defines that person's role.
Permissions are adjusted per user, module by module and page by page.
You can also reset the password of someone who forgot their access.
Editing a person happens in its own window, with organized fields.
This is the area that ensures each profile only sees what it should see.

---

<a id="public-pages"></a>

## 🌐 Public pages in detail

The student does not need an account to take part in the main stages.
They receive a link and answer on their phone, in a simple way.

| Public page | When the student uses it |
| --- | --- |
| Enrollment | To sign up for an open class |
| Entry survey | At the start of the course, telling who they are |
| Satisfaction survey | To evaluate the course experience |
| Exit survey | At the end, telling what changed for them |
| Brand record | To register their relationship with the project brand |

These pages were designed for phones first.
Large text, a clear field and a button that is easy to tap.
Whoever answers a survey in a social project often only has a phone.
If the page freezes or confuses, the answer simply does not come.
That is why simplicity here is not a detail, it is a requirement.

---

<a id="tickets-manual-video-lessons"></a>

## 🎫 Tickets, manual and video lessons

Every team has requests, questions and urgencies along the way.
The tickets area organizes this on a visual Kanban board.
Each ticket is a card that moves across columns as it progresses.
Clicking the card opens the detail, with conversation and history.
In the public demo, it is through the Tickets button that you talk to me.
If you test it and want to ask for access, an adjustment or a conversation, just open a ticket.

The online manual explains the system inside the system itself.
The video lessons show how to use it on video, for those who learn better by watching.
I insisted on this because a good system is a system the team can use.
There is no point in a pretty screen if nobody knows where to click.

---

<a id="flows"></a>

## 🔄 Step by step flows

Here I describe the most important paths the way they happen.
Read as if you were using the system for the first time.

### Flow 1: from enrollment to certificate

1. Coordination creates the project and links it to the client and the contract.
2. Inside the project, they create the course or choose a course already registered.
3. They create the class in the guided step by step, with dates and facilitator.
4. They assemble or choose the enrollment form for that class.
5. The system generates the public enrollment link for the class.
6. The team shares the link by message, social media or poster.
7. The student opens the link on their phone and fills in the enrollment.
8. The response lands in area 1 of the class, pre-enrollment, already organized.
9. Coordination checks the list and confirms the enrollments.
10. At the start of lessons, the student answers the entry survey.
11. That response feeds area 2 and the socioeconomic profile of the class.
12. During the course, the facilitator records attendance for each lesson.
13. Attendance appears in area 3 and in the class indicators.
14. In the middle and at the end, the student answers the satisfaction survey.
15. If there is consulting, the records go into area 5.
16. At the end of the course, the student answers the exit survey.
17. Coordination opens area 7 and sees the final result of the cycle.
18. They generate the certificates using the template already configured.
19. Finally, they export the report and account to the funder.

Notice that nobody typed the student's name ten times.
The data was born at enrollment and was reused all the way to the certificate.
It is this reuse that saves the team's time.

### Flow 2: facilitator recording attendance

1. The facilitator logs in and lands on their dashboard.
2. They see their classes and the closest lessons.
3. They click my classes and choose the class of the day.
4. They open the attendance screen for that class.
5. The list of students appears ready, without them assembling anything.
6. They mark who came and who was absent, student by student.
7. If they need to check someone, they open the student profile right there.
8. They save and the system confirms the recording.
9. Attendance already enters the class dashboard in the educational area.
10. Coordination sees the same number, without asking the facilitator for a spreadsheet.

If the team already recorded attendance in a spreadsheet, there is also a path.
In the attendance area of the class, you can import the file.
The system reads the spreadsheet and organizes the records on the screen.

### Flow 3: generating a report for the funder

1. Coordination opens the educational area and enters the project.
2. They look at the project dashboard and the demographic profile.
3. They open the class and go through the areas of the cycle.
4. In area 2, they check who entered the course.
5. In area 3, they check attendance across the lessons.
6. In area 4, they check student satisfaction.
7. In area 6, they compare exit with entry.
8. In area 7, they see the summary and the impact analysis.
9. They open the reports screen and choose the reading they need.
10. If the funder asks for a file, they export it to a spreadsheet.
11. The report comes out with data that came from the operation, not from memory.

### Flow 4: HR giving access to a new person

1. HR opens the people area and clicks to invite.
2. They enter the basic data and the person's role.
3. They define the department and their role in the system.
4. They adjust permissions by module and by page.
5. The person receives the invitation and creates their own access.
6. When they log in, they see only the modules released for them.
7. If one day they forget their password, HR resets it in a few clicks.

### Flow 5: student answering a survey on their phone

1. The team shares the survey link for the class.
2. The student opens the link, without needing a login or a password.
3. They answer question by question, on a simple screen.
4. When they send it, they see confirmation that it worked.
5. The response goes straight into the dashboard of the corresponding area.
6. Coordination follows the responses arriving in real time.

---

<a id="results-and-impact"></a>

## 🌟 Results and impact

Here I need to be honest with you, as I would be in an interview.
I will not invent a savings percentage or a number of students served.
Real impact, in this project, is measured by what stopped being scattered.
So I describe the result the way it appears in the team's day to day life.
If one day the operation wants to measure it with numbers, the system already keeps the data for that.

### Three worlds registered in the same place

The most visible result is the end of fragmented information.
The educational, business and people worlds live in the same system.
The class knows which project it was born from, and the project knows which client it came from.
The contract that funds the class does not get lost in a separate folder.
And the team member who cares for the class has a role, department and permission registered.
When someone asks who does what, for whom and with which class, the answer is there.

| Before, improvised | With Besouro SIS | Who feels the difference |
| --- | --- | --- |
| Enrollment in a loose form | Enrollment through a public link, landing straight in the class | Student and administrative team |
| Attendance in the facilitator's spreadsheet | Attendance recorded on screen and seen by coordination | Facilitator and coordination |
| Satisfaction survey forgotten in a folder | Response becoming a dashboard inside the class area | Coordination |
| Certificate assembled by hand, one by one | Template configured once and generated for the class | Administrative team and student |
| Contract and client in a separate file | Client, branch and contract linked to the project | Business management |
| Access agreed by word of mouth | Permission by module and by page, cared for by HR | HR and the whole team |
| Report assembled in a rush, from memory | Report born from data recorded in the operation | Coordination and funder |

### From enrollment to certificate, without retyping

The second result is the complete cycle of the class in a single place.
The story begins at pre-enrollment and ends at the final result.
Along the way, the entry survey shows who arrived.
Attendance shows who stayed, lesson by lesson.
Satisfaction shows how the experience was lived.
And the exit survey shows how the student leaves, compared with how they entered.
The certificate closes this cycle with the name that was born back at enrollment.
Nobody needs to type the same name again at each stage.
Less retyping means fewer errors in name, document and class.
And it means more team time to follow people, not files.

### Report for the funder, with evidence

The third result appears when it is time to account.
Whoever funds a social project wants to know who was served and what changed.
In Besouro SIS, this answer does not depend on anyone's memory.
The profile of who entered is in the entry survey.
Staying is in the attendance recorded by the facilitator.
The evaluation of the course is in the satisfaction survey.
The perceived change is in the comparison between entry and exit.
And the connection with client and contract is registered in the project.
Coordination opens the class areas, checks each reading and exports what they need.
Auditing also shows who accessed and who changed what.
This turns accountability into an act of checking, not of hunting for files.
For the funder, it is confidence. For the team, it is relief at the end of the project.

### The impact that does not appear in a chart

There is a quieter impact, which I make a point of registering.
The student answers on their phone, without an account and without a password to forget.
The facilitator records attendance on a screen that is theirs alone, without a giant menu.
The new team member logs in and sees only what their work requires.
And whoever gets lost has a manual, video lessons and a guided tour inside the system itself.
A system the team can use on its own is a system that stays alive.
In the end, Besouro SIS does not replace human care for the student.
It takes bureaucracy out of the way so that care can happen better.

---

<a id="stack"></a>

## 🛠️ Stack I used

I chose well known, stable tools that are good to maintain.
No trendy technology just to look modern on a resume.

| Layer | Technology | Why I used it |
| --- | --- | --- |
| Interface | React 18 | Reusable components and a mature ecosystem |
| Language | TypeScript 5 | The right type avoids silly errors before going to production |
| Build | Vite 5 | Starts fast in development and generates a light package |
| Style | Tailwind CSS 3 | Consistent visuals without fighting a giant style file |
| Components | Radix and shadcn | Ready and well tested accessibility and behavior |
| Routes | React Router | Navigation by module, with routes protected by permission |
| Data on screen | TanStack Query | Cache, reloading and server state under control |
| Forms | React Hook Form and Zod | Clear validation, with error messages people understand |
| Charts | Recharts | Readable dashboards and indicators for coordination |
| Database | PostgreSQL | Serious relational data, with row level access rules |
| Integration | REST API | Clear communication between the screen and the database |
| Files | jsPDF and XLSX | Certificate in PDF and report in a spreadsheet |
| Icons | Lucide | Clean and consistent icons on every screen |

### Architecture in simple language

Think of the system in three layers that talk to each other.
The first layer is the screen, made in React with TypeScript.
It is divided by module: educational, business, facilitator and HR.
Each module has its own menu, its pages and its own components.
Components that repeat live in a shared folder and are reused.

The second layer is communication, done through a REST API.
The screen asks for the data, the API answers, and the screen shows it.
TanStack Query takes care of the cache so the screen does not keep asking for nothing.
When something changes, the screen updates without the person needing to reload the page.

The third layer is the PostgreSQL database.
That is where students, classes, contracts, people and responses live.
The row level access rule protects the data according to the profile.
In other words, permission does not live only in the hidden button on the screen.
It also lives in the database, which is where protection needs to be.
Authentication ensures only those with an account and an invitation get in.
Public pages are the controlled exception, only for answering a form.

```text
Student on phone --► public page --► REST API --► PostgreSQL
Logged in team   --► React screen --► REST API --► PostgreSQL
                                          |
                                          `-► PDF, spreadsheet and report
```

In organizing the code, I separated page, component and rule.
A page assembles the screen, a component is the reusable piece.
Context holds global state, such as the logged in user and the theme.
A hook holds logic that repeats on more than one screen.
This separation is what lets the system grow without becoming a mess.
With 48 pages, organization is not a luxury, it is survival.

---

<a id="my-role"></a>

## 👩🏾‍💻 My role in the project

I am Nathália Carvalho, a software engineer and junior fullstack developer.
I am also a Biology teacher, and that changes the way I program.
At Territorialize, from August 2025 to May 2026, I led the junior team.
Our work was automation and artificial intelligence applied to the operation.
Besouro SIS was born inside this reality of a social development agency.

My role brought together three fronts at the same time.
The first front was understanding the real operation, listening to the team.
I asked where the spreadsheet broke and where rework lived.
The second front was designing the system flow from that listening.
That is where the cycle of 7 class areas came from, which is the heart of the project.
The third front was building and evolving the system with the team.
I organized deliveries and prioritized what unblocked the operation first.
And I made sure the screen spoke the language of whoever uses it, not the language of the programmer.

Being a teacher helped me in every screen decision.
Whoever has taught knows that confusing instructions generate repeated questions.
That is why the system has an online manual, video lessons and a guided tour.
That is why the public form is simple and designed for phones.
That is why the error message explains what to do, instead of just complaining.
Good technology, for me, is technology people can use on their own.

It was also the classroom that taught me to look at the whole cycle.
A teacher does not think only about today's lesson, they think about the student's year.
In Besouro SIS, I thought the same way about the class.
It is not enough to enroll, you have to follow, listen and close well.
The entry and exit surveys exist because of that view.
Comparing how the student arrived and how they left is accounting with truth.

### What I learned building it

| Learning | How it appears in the system |
| --- | --- |
| Listen before coding | The cycle of 7 areas came from the operation, not from my head |
| Permission is a business rule | Access by module, page and database row |
| A spreadsheet does not die overnight | Spreadsheet import in the class areas |
| The phone is the student's main screen | Simple and direct public pages |
| A report is born in the operation | Data recorded once feeds every reading |
| A junior team grows with process | Organized delivery, clear priority and constant review |

---

<a id="how-to-test"></a>

## 🧪 How to test

The fastest way to get to know Besouro SIS is the public demo.
It runs with sample data, made just for you to browse without fear.
No real student or client data appears there.

**[▶️ Open the demo](https://nathycarvalhodev.github.io/besouro-sis/)**

### Suggested test route

1. Open the demo and look at the home screen calmly.
2. Enter the educational module and go through the dashboard.
3. Open a project and see its dashboard and demographic profile.
4. Open a class and browse the 7 areas of the cycle.
5. See the enrollments list and open the record of a sample student.
6. Go through the business area and open clients and contracts.
7. Enter the facilitator area and see the agenda and my classes.
8. Open the attendance screen and imagine recording the lesson.
9. Go through the HR area and see people, roles and departments.
10. Open tickets and see the Kanban board working.
11. If you want to talk to me, open a request through the Tickets button.

### Running the project on your computer

If you are a developer and want to run it locally, this is the path.
You need Node.js installed and a PostgreSQL database configured.
Environment variables live in their own file, outside the code.
Never put a key or password directly in the source code.

```bash
# 1. Install dependencies
npm install

# 2. Configure environment variables
# copy the example file and fill it in with your values
cp .env.example .env

# 3. Start the development environment
npm run dev

# 4. Generate the production version
npm run build

# 5. Check the generated version
npm run preview
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the system in development mode |
| `npm run build` | Generates the optimized version for publishing |
| `npm run preview` | Shows the generated version, the way it will go live |
| `npm run lint` | Checks code standards and quality |

---

<a id="notes"></a>

## 📝 Honest notes

I prefer to be transparent here, as I would be in an interview.
The public demo uses sample data, created for browsing.
It serves for you to get to know the screens and flows of the system.
The real operation environment, with real data, is not exposed.
This is care for the student, the client and the team.

This repository presents the project and its complete documentation.
The complete operation code remains protected, as it should be.
In an interview, I happily present the architecture and selected excerpts.
I explain each decision, including the ones I would make differently today.
A real system has trade-offs, limits and learning, and I do not hide that.

It is also worth saying what this project does not try to be.
It is not a complete financial system, nor payroll.
It does not replace the human work of following the student closely.
It organizes information so that human work can happen better.
No tool makes the bond that a good facilitator makes in the classroom.
What the tool does is take bureaucracy out of the way of that bond.

If you got this far, thank you for reading and for your time.
If you test the demo, tell me what you thought through the Tickets button.
Good criticism helps me grow as a developer and as a teacher.
And if you are hiring, I would love to talk about your team.

---

<div align="center">

### 🪲 Besouro SIS

*From pre-enrollment to certificate, the entire life of the class in one place.*

**Nathália Carvalho** · Fullstack developer · Biology teacher

[LinkedIn](https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque/) · [Try the demo](https://nathycarvalhodev.github.io/besouro-sis/)

</div>
