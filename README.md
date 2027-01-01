<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />

> **About the images:** these are example illustrations, not screenshots. Names, addresses, and ticket details are sample values.

<h2>Slideshow</h2>

- ### [osTicket Post-Install Configuration (PDF)](slideshow.pdf)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used</h2>

- Windows 10 (21H2)

<h2>Post-Install Configuration Objectives</h2>

- Create roles, departments, and teams
- Add agents and end users
- Allow users to open tickets without registering
- Set service level agreements (SLAs)
- Create help topics

<h2>Configuration Steps</h2>

<h3>Get oriented</h3>

<p>
<img src="images/01-panels.png" width="80%" alt="Example illustration: Know the two staff panels"/>
</p>

**1. Know the two staff panels.** Sign in at `http://localhost/osTicket/scp/login.php` and use the link at the top of the page to switch panels. The menus change with the panel, so check which one is open if an option seems to be missing.

<br />

<h3>Organize the staff</h3>

<p>
<img src="images/02-roles.png" width="80%" alt="Example illustration: Create a role"/>
</p>

**2. Create a role.** Compare the built-in roles first, such as *View only* and *All Access*. In a real organization, give each person only the access the job needs. An unrestricted role is useful here for testing.

<br />

<p>
<img src="images/03-departments.png" width="80%" alt="Example illustration: Create a department"/>
</p>

**3. Create a department.** Support handles everyday requests, and SysAdmins handles escalated system problems. An agent sees tickets only in the departments they can access.

<br />

<p>
<img src="images/04-teams.png" width="80%" alt="Example illustration: Create a team"/>
</p>

**4. Create a team.** An Online Banking team could include a system administrator and a help desk agent. A ticket can then be assigned to the group without moving either person to a new department.

<br />

<p>
<img src="images/05-agents.png" width="80%" alt="Example illustration: Add the agents"/>
</p>

**5. Add the agents.** John starts with view-only access on purpose, to show the effect of permissions in the ticket lifecycle lab. Set a password for each agent after creating the account.

<br />

<h3>Set up the customers</h3>

<p>
<img src="images/06-registration.png" width="80%" alt="Example illustration: Let anyone open a ticket"/>
</p>

**6. Let anyone open a ticket.** With registration not required, customers can open a ticket with just a name and an email address. A public help desk may want registration on to cut down on spam.

<br />

<p>
<img src="images/07-users.png" width="80%" alt="Example illustration: Add the end users"/>
</p>

**7. Add the end users.** Users are the customers who ask for help. They are separate from agents and have no access to the staff pages.

<br />

<h3>Define how tickets are handled</h3>

<p>
<img src="images/08-sla.png" width="80%" alt="Example illustration: Set the service level agreements"/>
</p>

**8. Set the service level agreements.** The schedule decides which hours count. A SEV-C ticket opened on Friday at 4 p.m., with an 8 a.m. to 5 p.m. schedule, uses one hour on Friday and seven on Monday. It becomes overdue on Monday at 3 p.m.

<br />

<p>
<img src="images/09-help-topics.png" width="80%" alt="Example illustration: Create the help topics"/>
</p>

**9. Create the help topics.** Topics act as categories. They help with sorting and reporting, but customers often pick the wrong one, so agents should check the topic during triage.

<br />

<h2>osTicket Series</h2>

Previous: [Prerequisites and Installation](https://github.com/shyampatel25/osticket-prereqs) | Next: [Ticket Lifecycle](https://github.com/shyampatel25/ticket-lifecycle)

<h2>Credit</h2>

Based on a lab exercise from the CourseCareers Information Technology course. The step explanations and slide illustrations are original.
