# post-install-config

<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>


This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket as an Admin.<br />




<h2>Environments and Technologies Used</h2>

- Microsoft Azure

  Microsoft Azure is Microsoft's cloud computing platform. It lets businesses, developers, and individuals use Microsoft's internet-based computing services instead of having to buy and maintain their own physical servers and IT infrastructure.

Think of Azure as renting computers, storage, databases, and software over the internet from Microsoft.

- Remote Desktop

   Remote Desktop is a technology that allows you to access and control another computer from a different location using the internet or a network.

Basically, it's like sitting in front of another computer even though you're physically somewhere else.


- osTicket system

  osTicket is a free, open-source help desk and ticketing system used by IT support teams to manage, track, and resolve technical problems reported by employees or customers.

Basically, osTicket is a system where people submit IT problems, and IT support technicians receive, manage, and resolve those problems through tickets.

<h2>Operating Systems Used </h2>

- Windows 11
- Garuda Linux (Linux is a free and open source operating software and there are different distributions of Linux, aka versions. Garuda is a distribution of Linux that I prefer to use)

<h2>Post-Install Configuration Objectives</h2>

- Configure Roles (for grouping permissions)
- Configure Departments (Ticket Visibility, Help Desk vs SysAdmins, vs Networking)
- Configure Teams (putting people from different departments into teams)
- Allow anyone to create tickets
- Configure Agents (workers)
- Configure Users (customers)
- Configure SLA (amount of urgency/ how long a ticket has to be completed before considered overdue)
- Configure Help Topics (For when users create a ticket)

<h2>Configuration Steps</h2>

<p>
  <img width="1580" height="822" alt="logging-in-to-microsoft-azure" src="https://github.com/user-attachments/assets/9abdecd4-a79e-4413-a540-d309c047d940" />

</p>

<p>
  First, I'm going to login in to Microsoft Azure. This is the first screen I see after logging in. From here, near the top of the screen where it says "Azure Services" it says "Virtual Machines". I'll click that to go to the virtual machines that I have already created beforehand. 
</p>

<p>
<img width="1906" height="859" alt="screenshot-microsoftazure-osticket-vm" src="https://github.com/user-attachments/assets/0416999a-ee6f-4135-acfc-f025093d8ef8" />

</p>
<p>
First thing I'll head to Microsoft Azure using this link: https://portal.azure.com, then I'll log in. I created a Windows 11 virtual machine in Microsoft Azure and I have named it (osticket-vm). Beforehand, I have already setup osTicket on this virtual machine and will not go in to how it was setup. The focus of this lab is post-installion configurations.
  
  I'll need the public IP address, username, and password of the virtual machine so I can use remote desktop to connect to the virtual machine. You can see the public IP address in the photo. 
</p>
<br />

<p>
<img width="1915" height="1078" alt="screenshot-garudalinux-rdp" src="https://github.com/user-attachments/assets/c072daaa-5e8e-4f68-94f4-d66913a8015e" />

</p>
<p>
The software I'm using on my laptop is Garuda Linux. Here you can see I'm using Remmina, a Remote Desktop Protocol application, one of the main options for using RDP on Linux.
  
  To connect to the virtual machine (osticket-vm), I need to enter a name for the connection profile. I have named the connection name "osticket-vm" to keep things simple. Worth noting, if you're using remote desktop to connect to a Windows computer, the protocol will always be RDP. So, next to "Protocol" there is a drop down menu. I have selected "RDP: Remote Desktop Protocol" since I'm connecting to a Windows 11 virtual machine. From there next to where it says "Server", you type in the public IP address of the machine you want to connect to. Next you type in the username and password in the corresponding fields. From here I'll connect to the Windows 11 virtual machine by pressing the connect button.
</p>
<br />

<p>
<img width="1856" height="1027" alt="screenshot-osticket-adminloginscreen" src="https://github.com/user-attachments/assets/4425dd80-5518-498a-a02f-64705776f6f2" />

</p>

<p>
Here I have just logged in to the virtual machine. All I did was open a browser and pasted this link "http://localhost/osTicket/scp/login.php" into the browser bar, and again this link only works because osTicket has already been set up on the virtual machine. 
  
  That will take me to the osTicket admin login screen. I'll type the username and password that I have already when I created the osTicket environment then I'll click "login". The scenario here is simulating if you just got to work and are logging in to your work computer. 
</p>

<h2>Configuring Roles </h2>
<br />

<p>
<img width="1826" height="1014" alt="screenshot-osTicket-agents-to-roles-configuration" src="https://github.com/user-attachments/assets/09b2df0a-d8ae-43ee-81b4-130095393ba1" />
</p>

<p>
 Ok I have just been logged in to osTicket. From here I'll click the "Agents" button, then I'll click the "Roles" button. I'll create a "Supreme Admin" role. The point of Roles is for grouping permissions.
</p>

<p>
  <img width="1826" height="1014" alt="screenshot-adding-new-role" src="https://github.com/user-attachments/assets/081af633-3a33-4001-8c78-76440cb30b3d" />

</p>

<p>
  From here, I'm going to click "add new role"
</p>

<p>
  <img width="1811" height="1011" alt="screenshot-creating-supremeadmin" src="https://github.com/user-attachments/assets/92324b73-fa15-4e6d-bfe5-f9f8f7d7b43d" />

</p>

<p>
  Here I'm creating a "Supreme Admin" role, and I'm going to give it all permissions to do everything in osTicket. You'll see in the screenshots all the specific permissions that will be granted to the "Supreme Admin".
</p>

<p>
  <img width="1817" height="1004" alt="screenshot-giving-all-permissions-to-supremeadmin" src="https://github.com/user-attachments/assets/806444e6-e584-4766-8852-5a359448ab59" />

</p>

<p>
  Here I clicked "Permissions" , and under "Tickets", "Tasks", and "Knowledgebase" I'm going to check every box then click "Add Role". Then the "Supreme Admin" role will be created. 
</p>

<p>
  <img width="1807" height="1038" alt="screenshot-supremeadmin-role-created" src="https://github.com/user-attachments/assets/7eb86877-8414-4496-9fe8-4e31aa6edf99" />

</p>

<p>
  "Supreme Admin" role has been created.
</p>

<h2> Configuring Departments</h2>

<p>
  <img width="1824" height="1008" alt="screenshot-adding-sysadmin-department" src="https://github.com/user-attachments/assets/10e577c1-99ab-4ce4-8f4c-806bfbaa29d5" />

</p>

<p>
   Okay, so now I want to configure Departments. Worth noting, I'm still under the agents tab, but under that I'll click the "departments" button. Here I'm on the Departments page, and I'll click "Add New Department". I'll be creating a new department called "SysAdmins". Departments will be for ticket visibility, different departments will be able to view specific tickets designated for specific departments.
</p>

<p>
  <img width="1878" height="1043" alt="screenshot-creating-sysadminsdepartment" src="https://github.com/user-attachments/assets/5d2de449-5d4f-4934-94bc-6d1fcc96f7e7" />

</p>

<p>
  <img width="1861" height="1036" alt="screenshot-creating-sysadminsdepartment-pt2" src="https://github.com/user-attachments/assets/8b8de0ff-9412-4d9c-af8b-9051fe396c2e" />

</p>

<p>
  Here you can see I'm creating a "SysAdmins" department, making sure that in the "Parent" section, it's listed as a "Top Level Department" so the department will be able to see all tickets. For now, that's all I'll configure, then I'll hit "Create Dept" at the bottom of the screen.
</p>

<p>
  <img width="1854" height="1043" alt="screenshot-sysadminsdepartment-created" src="https://github.com/user-attachments/assets/9b519d0c-48ec-49fd-9590-727fbc3d7e28" />

</p>

<p>
  "SysAdmins" department has been created.
</p>

<h2>Configuring Teams</h2>

<P>
  <img width="1827" height="1047" alt="screenshot-creating-onlinebanking-team" src="https://github.com/user-attachments/assets/929bf863-83d0-4d7d-a135-05e191aaa078" />

</P>

<p>
  Now I'm going to create an "Online Banking" team. The point of teams is if you want to create a group of people who are all from different departments. Under the "Agents" tab, click "Teams", then click "Add New Team".
</p>

<p>
  <img width="1849" height="1042" alt="screenshot-actually creating-onlinebanking-team" src="https://github.com/user-attachments/assets/00ab0f31-0d6d-4330-b92c-f74ce2a3f752" />

</p>

<p>
  This is the screen that pops up to create a new team. Here I'm creating the "Online Banking" team, from here I"ll click "Create Team".
</p>

<p>
  <img width="1836" height="1047" alt="screenshot-onlinebankingteam-created" src="https://github.com/user-attachments/assets/c7caeb8d-d092-40d4-84d3-1abe86930faf" />

</p>

<p>
  "Online Banking" team has been created.
</p>

<h2>Allowing any User to create tickets(regardless if they have an account or not)</h2>

<p>
  <img width="1844" height="1045" alt="screenshot-settings-usersettings" src="https://github.com/user-attachments/assets/a759b1ba-2bb5-42e3-a24c-0a2cb173d98e" />

</p>

<p>
  Now I'm going to adjust the settings so that any End User can create a ticket, without the need to have an account. I'll go to "Settings", then "User" settings. Where it says, "Registration Required", I want to make sure that box is left unchecked.
</p>

<h2>Configuring Agents</h2>

<p>
  <img width="1825" height="1051" alt="screenshot-addnewagents-panel" src="https://github.com/user-attachments/assets/c8c73f17-2cd1-4e4a-bc8c-70d0914215ff" />

</p>

<p>
  Next, I'm going to create two "Agents". Agents, for example, are when a company hires new employees so Agent accounts get created for new hires. I'll be creating, "Jane (Dept: SysAdmins)" and "John (Dept: Support)".
  
  In the Admin panel, I go to "Agents", then "Add New Agent". The following screenshots will show me creating both "Agents" and permissions I have decided they'll have.
</p>

<p>
  <img width="1835" height="1040" alt="janedoe" src="https://github.com/user-attachments/assets/e9013f31-c279-4427-a469-8a1a2e05b470" />

</p>

<p>
  <img width="1834" height="1045" alt="creatingjane-1" src="https://github.com/user-attachments/assets/ab13d348-9502-46f3-973d-32453b080afc" />

</p>

<p>
  <img width="1833" height="1046" alt="creatingjane-2" src="https://github.com/user-attachments/assets/b44d11f1-0893-40d2-a376-29f9a5275e85" />

</p>

<p>
  <img width="1837" height="1046" alt="creatingjane-3" src="https://github.com/user-attachments/assets/6345da2c-68f5-4ce9-90b2-6f52b455b214" />

</p>

<p>
  Once I have configured all the Agent settings to my liking, I'll click the "Create" button to create the agent. That will be the process for the next Agent as well.
</p>

<p>
  <img width="1846" height="1044" alt="creatingjohn-1" src="https://github.com/user-attachments/assets/832f1829-aa7a-41ee-a6d3-89374871a4ee" />

</p>

<p>
  <img width="1844" height="1041" alt="creatingjohn-2" src="https://github.com/user-attachments/assets/1c86e04c-d2a6-4c3e-b57e-0d059a4f9198" />

</p>

<p>
  <img width="1848" height="1042" alt="bothjaneandjohncreated" src="https://github.com/user-attachments/assets/571dff8c-c32c-4463-9d17-8fb5ffe9bb8f" />

</p>

<p>
  Here are both "Jane" and "John" Agent accounts created.
</p>

<h2>Configuring Users</h2>

<p>
  <img width="1837" height="1041" alt="creatinguser-karen" src="https://github.com/user-attachments/assets/abcacc01-b4cb-4f29-9f89-a86d4d193860" />

</p>

<p>
  Next, I'll add a "User", I'll call her "Karen". For that I go to the "Agent Panel" near the top of the screen. Then I click "Users", after that click "Add User".
</p>

<p>
  <img width="1848" height="1045" alt="karenflores-user-creating" src="https://github.com/user-attachments/assets/821faf8a-2dfe-4e1d-afd8-b6e9df2e674f" />

</p>

<p>
  Here I'm creating the user account, then I'll click "Add User".
</p>

<p>
  <img width="1847" height="1038" alt="karen-hasbeencreated" src="https://github.com/user-attachments/assets/3e544610-bdcb-4aa3-9f44-a4c9d3b4c15e" />

</p>

<p>
  User account for Karen has been created.
</p>

<h2>Configuring SLA's</h2>

<p>
  <img width="1848" height="1046" alt="manage-then-SLA" src="https://github.com/user-attachments/assets/ea55cc51-044c-4a79-ab4d-6fcc88c5c7bc" />

</p>

<p>
  Now I'm going to configure SLAs, which basically is the urgency of the business problem that has been addressed in the ticket and how much time you have to fix the problem, whether that's responding to a ticket, or completing a ticket, etc. For that, I'll go back to the Admin panel at the top of the screen. Then I click the "Manage" button, then "SLA". Then I click "Add new SLA plan".
</p>

<p>
  <img width="1848" height="1046" alt="manage-then-SLA" src="https://github.com/user-attachments/assets/e911fb40-5e0f-424e-8eb9-91374fe4cd06" />

</p>

<p>
  I'm going to create three SLAs:

  Sev-A (Grace Period: 1 hour, Schedule: 24/7)

  
Sev-B (Grace Period: 4 hours, Schedule: 24/7)


Sev-C (Grace Period: 8 hours, Business Hours)

--------------------------------------------------------------------------------------------------------------------


Sev-A: for a really bad problem that affects a business in a really bad way and must be fixed ASAP! In this example, if the ticket hasn't been resolved in an hour from when it was posted, the ticket will be considered overdue. Also the ticket must be worked on 24/7 until resolved. 


Sev-B: for a slightly less bad problem. In this example, an employee would have 4 hours to fix the issue and if not completed by then, will be considered overdue. Also if needed, ticket canbe worked on 24/7 until completed.  


Sev-C: for a problem that really isn't that bad. The ticket has 8 hours to be completed until considered overdue. This SLA is for very minor problems, so the ticket only needs to be worked on during business hours.

The grace period is if the ticket hasn't been resolved by the specified hour amount it is considered overdue.
</p>

<p>
  <img width="1835" height="1042" alt="Sev-A-configuring" src="https://github.com/user-attachments/assets/8846ab5c-4a81-46c3-b68d-48854c18c33e" />

</p>

<p>
  Configuring Sev-A. I'll set everything to what I mentioned above, then click "Add Plan".
</p>

<p>
  <img width="1860" height="1044" alt="sev-B-configuration" src="https://github.com/user-attachments/assets/20d84851-05ff-4388-b28c-98ef4b32f555" />

</p>

<p>
  Configuring Sev-B. I'll set everything to what I mentioned above, then click "Add Plan".
</p>

<p>
  <img width="1849" height="1040" alt="Sev-C-configuration" src="https://github.com/user-attachments/assets/565da12c-2dc6-4fa5-8e73-797602aa9645" />

</p>

<p>
  Configuring Sev-C. I'll set everything to what I mentioned above, then click "Add Plan".
</p>

<p>
  <img width="1838" height="1038" alt="allserviceagreements-created" src="https://github.com/user-attachments/assets/dc13a050-2333-4f3d-8d68-8249a565ca16" />

</p>

<p>
  All service agreements created.
</p>

<h2>Configuring Help Topics</h2>

<p>
  <img width="1842" height="1047" alt="helptopics-screen" src="https://github.com/user-attachments/assets/59a93428-3b3d-4664-aedc-9b71fbe9f410" />

</p>

<p>
  Now I'm going to configure "Help Topics". That comes in to play when whoever is creating a ticket, they'll have categories for specific types of issues that a ticket can fall under. For that, go to "Admin Panel", "Manage", then "Help Topics". I'll click "Add New Help Topics".


  I'm going to create these Help Topics:

  Business Critical Outage

  
Personal Computer Issues


Equipment Request


Password Reset


Other

</p>

<p>
  <img width="1831" height="1043" alt="bussinesscriticaloutage-setup" src="https://github.com/user-attachments/assets/64451a82-6c69-4daf-b74d-f91aa9d580c6" />

</p>

<p>
  This is the screen that pops up to create Help Topics. Here I'm creating the "Business Critical Outage" Help Topic. Then I'll click "Add Topic". That's all it takes to create Help Topics.  I'll be using this exact process to create all the Help Topics. 
</p>

<p>
  <img width="1837" height="1041" alt="all-help-topics-created" src="https://github.com/user-attachments/assets/d9f5ee65-92bc-4778-8c07-4f5dfe144d1d" />

</p>

<p>
  Here you can see all the Help Topics I've created. 

  That concludes a general setup after creating an osTicket system.
</p>
