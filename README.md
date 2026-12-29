# Fundora admin portal

The page for the Fundora team. Clients use a different page: https://hellofundora2-oss.github.io/fundoraai/

There is no password and no secret key in these files. Who may open what is decided by the rules inside the database:

- Three locks: a Google account whose email stands in the table `team`, that person's own admin password, and one saved device (phone or computer). The database keeps only a fingerprint of the password and of the device.
- The first login saves the device. Another one can not take its place by itself: the owner first lets the old one go on the page Security ("I change my device", or "Forget this device" for somebody on the team). The next login saves the new one.
- The old device is lost or broken? The owner opens the database in the Firebase console, table `dev`, and deletes the line with that email. The next login saves the new device.
- Someone new on the team starts without any page. The owner switches on, page by page, what each person may open (Clients, Inbox, Tasks, News, Settings, Problems, Log, Team), or picks a usual set such as Support agent. The database checks it as well.
- Someone new has to ask for access. The owner approves and removes people, and so do the people the owner has chosen with the switch on the Team page. Nobody can remove the owner, and only the owner can choose people. The owner is marked by hand in the Firebase console, never from a website.
- Only the owner can delete a client's data. The portal asks three times, and the last answer has to be typed.
- Every login, every wrong password, every client that someone opens or deletes and every change of the team is written in the table `log`. The portal can not change or delete those lines.
- What a client enters is private. The team sees only name, email, age, client ID, when somebody joined and was last here, and how long the website was in use. The entries open only when the client has pressed "Share with support" in the last 7 days, and the database itself refuses everything else.
- Fundora is for people of 18 and older.
- The page Inbox holds the messages from the Help form and the waiting list. Only the team can read them. An answer that is written there goes out by email within a minute, and only to the person who wrote.
- The team can write notes and tags about a client, say who takes care, and keep a list of tasks. These things stand apart from what the client enters. They are deleted together with the client.
- News holds articles, newsletters and messages for the app. The newsletter goes only to people who have said yes to it, and only the owner can send it.
- Settings holds the texts for search engines, the price, the numbers behind the tips, the questions of the welcome page and ready answers. The website does not read them yet.
- Only the owner can download a backup. It holds no passwords and nothing that clients enter.
