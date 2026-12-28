# Fundora admin portal

The page for the Fundora team. Clients use a different page: https://hellofundora2-oss.github.io/fundoraai/

There is no password and no secret key in these files. Who may open what is decided by the rules inside the database:

- Two locks: a Google account whose email stands in the table `team`, and that person's own admin password. The database keeps only a fingerprint of the password.
- A third lock, switched on by the owner on the page Security: a new 6-digit code for every login. It goes by email to the owner of Fundora only, works for 10 minutes and for one login, and allows 5 tries. The database keeps only a fingerprint of it, and it opens nothing before the right code is typed. If no email comes, the owner can switch it off in the Firebase console: table `team`, the line with the own email, `mc` to `false`.
- Someone new has to ask for access. The owner approves and removes people, and so do the people the owner has chosen with the switch on the Team page. Nobody can remove the owner, and only the owner can choose people. The owner is marked by hand in the Firebase console, never from a website.
- Only the owner can delete a client's data. The portal asks three times, and the last answer has to be typed.
- Every login, every wrong password, every client that someone opens or deletes and every change of the team is written in the table `log`. The portal can not change or delete those lines.
- What a client enters is private. The team sees only name, email, age, client ID, when somebody joined and was last here, and how long the website was in use. The entries open only when the client has pressed "Share with support" in the last 7 days, and the database itself refuses everything else.
- Fundora is for people of 18 and older.
- The page Inbox holds the messages from the Help form, the waiting list and the form for companies. Only the team can read them.
