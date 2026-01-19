<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- A running Windows 10 VM in Azure with osTicket installed (from previous labs)
- Access to both:
  - Admin Panel (for configuration)
  - End-User Portal (for ticket submission)
- Created users: Karen and Ken (end-users)
- Created agents: John and Jane (help desk agents)



<h2>Ticketing Steps</h2>

<b>Create a Ticket as End User (Karen)</b>

- In the End-User Portal, log in as <b>Karen</B>.
- Open a new ticket.
- Help Topic: <b>Report a Problem</b> (although the correct one should be <b>Business Critical Outage</b>).
- Issue Summary:
  - My employees are reporting that users can no longer access the online banking portal.
  - Those who occasionally access it cannot log in.
- Submit the ticket as <b>Karen</b>.

<img width="975" height="912" alt="image" src="https://github.com/user-attachments/assets/0f7ee088-7a5c-45b1-8bf7-f7b8ad44b773" />


 <b>Review Ticket as Agent (John)</b>

- Log into the Agent Panel as <b>John</b>.
- If you cannot see the ticket, log back in as the admin user and reassign the ticket to the <b>Support</b> department (since <b>Maintenance</b> was archived).
- Once fixed, John can see the ticket.
- Observe defaults:
  - Priority = Normal
  - Department = Support
  - SLA = Default SLA
  - Assigned To = Unassigned

<img width="975" height="419" alt="image" src="https://github.com/user-attachments/assets/0f702f99-d648-46f4-9c3d-f8402a5d37a7" />


<b> Update Ticket Properties</b>

As John, review the seriousness of the issue.

- Change SLA to <b>Sev-A</b> (1-hour response, 24/7).
- Update Help Topic to <b>Business Critical Outage</b>.
- Add notes that customers cannot access online banking; severity is high.
- Assign the ticket to the <b>Online Banking Team</b> (which Jane is part of).
- Observe the ticket history log showing changes (Help Topic, SLA, assignment).

<img width="975" height="281" alt="image" src="https://github.com/user-attachments/assets/c4d1f202-b7aa-4412-a39b-1fb12265bfa1" />

<img width="975" height="717" alt="image" src="https://github.com/user-attachments/assets/44953446-db9a-44d4-8390-69717ca2f9f4" />


<b>Work Ticket as Agent (Jane)</b>

- Log in as Jane.
- Open the ticket and assign it to yourself.
- Add a note, for example:
  - Suspect the issue may be related to a recent update.
  - Will investigate and roll back if necessary.
- Pretend investigation finds the update was the root cause → rollback fixes the system.
- Post another note:
  - Root cause was a recent update. Rolled back changes.
  - Online banking restored. Vendor notified for permanent fix.
- Change ticket status to <b>Resolved</b>.

  <img width="975" height="344" alt="image" src="https://github.com/user-attachments/assets/81528637-b675-4b50-a0ba-bf3015fe3ac1" />

  <img width="975" height="148" alt="image" src="https://github.com/user-attachments/assets/273b3c41-7f35-4f3d-ba3f-e3908338dc69" />

  <img width="975" height="399" alt="image" src="https://github.com/user-attachments/assets/b0286174-6688-44f5-8395-92f705f7a389" />

  <b> Verify Closed Ticket </b>

- Log out as <b>Jane</b>, log in as an <b>Admin User</b>, and navigate to <b>Closed Tickets</b>.
- Confirm that the resolved ticket appears with its full history and resolution notes.

<img width="975" height="361" alt="image" src="https://github.com/user-attachments/assets/b87bbefa-ee0d-489f-b17e-14ff7cefa1bd" />














