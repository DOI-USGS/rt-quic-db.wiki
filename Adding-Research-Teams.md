Follow these instructions whenever a new research team is to be added. First, the intended admin user will register a new account. Second, a developer will create the new team and affiliate the user record with the new team.

## Team Admin User Registration

Before a new team can be created, the organization will need to specify a person who will serve as the Team Admin. This person will register as a new user, using the following steps:

1. Create a new user and select "Create New Team".
2. You will not be able to login (technically, the user is an inactive user affiliated with this dummy team)
3. Email developer team with your name, the email address associated with your account, and name of your new team.

## Team Creation and Team Admin Affiliation

Because new team creation is a rare event that only needs to be completed once for a research team, currently the process is not automatic. A Quake developer will have to perform the following steps to create the team and affiliate the Team Admin with that newly-created team record.

In the example below, assume the Team Admin has `user_ID = 45` and the new team will have `team_ID=6`.

1. Run query and inspect results to find user_ID: `Select * from users;`
2. Run query to create new team record: `INSERT INTO team (name) VALUES ("TEAM NAME");`
3. Run query and inspect results to find newly created team_ID: `Select * from team;`
4. Run query to delete existing affiliation with dummy team: `Delete from teamaffiliatedwithuser where user_ID=45;`
5. Run query to affiliate user and team: `INSERT INTO teamaffiliatedwithuser (team_ID, user_ID) VALUES (6, 45);`
6. Run query to add all security points to the admin user: 
       `Insert into usersecurity (user_ID, security_point_ID) Select 45, ID from c_security_points;`
7. Run query to activate user: `Update users set activated=1 where ID=45;`

Note that Step 6 grants all security points to this user.