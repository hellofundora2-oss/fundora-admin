# Fundora admin portal

The page for the Fundora team. Clients use a different page: https://hellofundora2-oss.github.io/fundoraai/

There is no password and no secret key in these files. Who may open what is decided by the rules inside the database:

- Two locks: a Google account whose email stands in the table `team`, and that person's own admin password. The database keeps only a fingerprint of the password.
- Someone new has to ask for access. Only the owner can approve or remove people. The owner is marked by hand in the Firebase console, never from a website.
- Every login, every wrong password, every client that someone opens and every change of the team is written in the table `log`. The portal can not change or delete those lines.
- Clients under 18 show only their name, email and age.
