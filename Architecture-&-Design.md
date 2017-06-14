## Application Architecture

#### Visual

![](https://github.com/1dv430/jp222vq-project/blob/master/config/images/Application%20Diagram.jpg)

## Database Structure

#### Visual

![](https://github.com/1dv430/jp222vq-project/blob/master/config/images/Database%20Diagram.jpg)

#### Specification

|<sub>Table</sub>|<sub>Desc</sub>|<sub>Features</sub>|
|----|----|----|
|<sub>User</sub>|<sub>Each user features information fetched from the [oAuth](https://oauth.net/)-service of [Facebook](https://developers.facebook.com/docs/facebook-login/manually-build-a-login-flow)</sub>|<sub>[UNIQUE INDEX (id)](https://dev.mysql.com/doc/refman/5.7/en/create-index.html)</sub>|
|<sub>Activities</sub>|<sub>Child Table of User Table. Features information about an activity.</sub>|<sub>[PRIMARY KEY(id)](https://www.w3schools.com/sql/sql_primarykey.asp),<br>[FOREIGN KEY(host_id) REFERENCES user(id)](https://dev.mysql.com/doc/refman/5.7/en/create-table-foreign-keys.html)</sub>|
|<sub>Tag</sub>|<sub>No child table. Holds tags</sub>|<sub></sub>|
|<sub>Chat</sub>|<sub>Child table of Activities Table. Features chat information</sub>|<sub>[PRIMARY KEY(id)](https://www.w3schools.com/sql/sql_primarykey.asp),<br>[FOREIGN KEY(activity_id) REFERENCES activities(id)](https://dev.mysql.com/doc/refman/5.7/en/create-table-foreign-keys.html)</sub>|
|<sub>Message</sub>|<sub>Child table of Chat Table. Features message text, chat and sender</sub>|<sub>[PRIMARY KEY(message_id)](https://www.w3schools.com/sql/sql_primarykey.asp),<br>[FOREIGN KEY(message_chat_id) REFERENCES chat(id)](https://dev.mysql.com/doc/refman/5.7/en/create-table-foreign-keys.html)</sub>|

## Use Cases

#### Visual

![](https://yuml.me/diagram/scruffy/usecase/%5BCustomer%5D-(Add%20Activity),%20(Add%20Activity)%3C(Provide%20title%20tag%20desc%20location),%20%5BCustomer%5D-(Edit%20Activity),%20%5BCustomer%5D-(Delete%20Activity),%20%5BCustomer%5D-(Join%20Activity),%20(Join%20Activity)%3E(Added%20to%20group%20chat).png)

![](https://yuml.me/98c15b62.png)

![](https://yuml.me/diagram/scruffy/usecase/%5BAttender%5D-(Completed%20Activity),%20(Completed%20Activity)%3E(Rate%20user%20attendees),%20(Completed%20Activity)%3E(Rate%20Host),%20%5BHost%5D-(Completed%20Activity%20Host),%20(Completed%20Activity%20Host)%3E(Rate%20user%20attendees).png)