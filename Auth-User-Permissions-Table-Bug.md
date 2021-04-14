When registering a new role (other than Admin or Case Worker), there is a bug that sometimes occurs in which the registered role is not able to view client information when logged in. This is because the permissions in the auth_user_groups table are not set and chances are the user is not even in the table. We have circumvented this issue by manually adding the new user to the table using their given permissions. Eventually, the table migrations correct itself and registered users are automatically added to the table - the way it should be. The exact reason why this happens is unknown since the error lies within the table row generation of the django framework - not something in the StreetCard codebase.

For example:
insert into auth_user_groups values (4, 5, 9)

indicates that the row is row #4, and the 5th user in the auth_users table belongs to permission group 9 in the auth_groups table.