### Current entity-relationship model

![ER model for current database code(as of 4.5.2018)](https://i.imgur.com/rGHl6oC.png)

_ER model as of 4.5.2018_

### Database module interface

Status: currently waiting on backend team for input on what they want.

### From backend team
For the login and register endpoints: 
* On login, we'd like to send (POST) username or email, and have your database API return the hash of the password. Then we'll compare the user provided hash with the one in the database to verify credentials. 
* On Register, we'd like to send username, email, and password, and have the database API return username, email, and success message. 