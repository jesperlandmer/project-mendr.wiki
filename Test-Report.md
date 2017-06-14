## Introduction

<sub>Final test plan for the application. In this test plan, all the application resources will be tested and valued.
 The test also contains some user testing. The tests that fails in this report will be filed up in a bug report containing all application bugs that needs attendance.</sub>

## Objectives

#### User Testing

<sub>[User Testing Report](https://github.com/1dv430/jp222vq-project/wiki/User-Testing)</sub>


#### Unit Testing Resources
|<sub>Requirement</sub>|<sub>Object</sub>|<sub>Module</sub>|
|----|----|----|
|<sub>Functional</sub> |<sub>Module to check Authorization Header</sub>|<sub>`CheckAuthResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to perform Facebook-passport oAuth</sub>|<sub>`oAuth.js`</sub>|
|<sub>Functional</sub> |<sub>Module to add Event Resource</sub>|<sub>`AddEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to edit Event Resource</sub>|<sub>`EditEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to find Event Resource</sub>|<sub>`FindEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Event Resource</sub>|<sub>`GetEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to delete Event Resource</sub>|<sub>`DeleteEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to handle Event Resource</sub>|<sub>`HandleEventResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to add Chat Resource</sub>|<sub>`AddChatResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to edit Chat Resource</sub>|<sub>`EditChatResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Chat Resource</sub>|<sub>`GetChatResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Chats Resources</sub>|<sub>`GetChatsResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Chat Messages Resources</sub>|<sub>`GetMessagesResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get message Sender Resource</sub>|<sub>`GetSenderResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to add Tag Resource</sub>|<sub>`AddTagResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Tags Resources</sub>|<sub>`GetTagsResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to add Profile Resources</sub>|<sub>`AddProfileResource.js`</sub>|
|<sub>Functional</sub> |<sub>Module to get Profile Resources</sub>|<sub>`GetProfileResource.js`</sub>|

## Scope

###### Use Cases
* `Remaining Use Cases in `[Architecture & Design](https://github.com/1dv430/jp222vq-project/wiki/Architecture-&-Design)

## Requirements

#### User Testing
Required requirements specified in backlog

#### Application Modules
Required requirements specified in backlog

## Test Cases & Results

#### User Testing - Test can be found [here](https://github.com/1dv430/jp222vq-project/wiki/User-Testing)
<sub>**1.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Home page loaded accordingly. Got geolocation error when not sharing location<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> Small bug displaying "Error not sharing location"-modal even if location was shared first time. May be caused by cache tough.</sub><br>
<sub>**2.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Login was successful</sub><br>
<sub>**3.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Facebook Profile Data Fetched accordingly</sub><br>
<sub>**4.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> The map loaded accordingly with events</sub><br>
<sub>**5.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Went through form and submitted activity accordingly<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> User didn't quite understand how to add tags.</sub><br>
<sub>**6.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Page displayed activity info.<br>
&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> User wanted to see participants, and wanted to be able to press time & date.</sub><br>
<sub>**7.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Successfully updated activity data</sub><br>
<sub>**8.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> User found chat referencing created activity</sub><br>
<sub>**9.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Successfully cancelled participating event.</sub><br>
<sub>**10.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Successfully joined event.</sub><br>
<sub>**11.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Did receive chat message from other user in same event. Were able to send(blank) message<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> User weren't able to type any messages. Some kind of focus bug on body</sub><br>
<sub>**12.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Were able to cancel participating event<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> The buttons were displaying strangely</sub><br>
<sub>**13.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Searching went accordingly</sub><br>
<sub>**14.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Looked appealing. Some user data were displayed<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"> Not actually working</sub><br>
<sub>**15.** <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"> Successfully logged out</sub><br><br>
<sub>User also did report of slow loading. May be because slow internet. Application maybe need optimization</sub>

#### User Testing Result
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> **15 Pass**</sub><br>
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> **6 Fail**</sub><br>

#### Application Modules - Tests can be found [here](https://github.com/1dv430/jp222vq-project/tree/master/test)
##### `Passport.unit.test.js`
###### Token Strategy
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should be named facebook</sub>
###### Invalid Input
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should throw error</sub>
###### Authorization Request
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should be authenticated</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should provide profile data</sub>
##### `Database.unit.test.js`
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should CONNECT</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should ADD</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should FIND ONE</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should FIND ALL</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should EDIT</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> should DELETE</sub>
##### `AddEventResource.unit.test.js`
###### Add event resource to DB with Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should add event resource</sub>
##### `EditEventResource.unit.test.js`
###### Edit event resource from DB with Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should edit event resource</sub><br>
##### `FindEventResource.unit.test.js`
###### Find Event Data
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be fulfilled</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Response should be an object</sub><br>
##### `GetEventResource.unit.test.js`
###### Get Event Data
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be fulfilled</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should have correct properties</sub><br>
##### `HandleEventResource.unit.test.js`
###### Should be able to join or cancel activity
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> User should join activity</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> User should cancel activity</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Activity participants value should be changed on join</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Activity participants value should be changed on cancel</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should not be able to join already participated event</sub><br>
##### `AddTagResource.unit.test.js`
###### Add Tag Data to DB
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be fulfilled</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should add a tag resource</sub><br>
##### `GetTagsResource.unit.test.js`
###### Get Tags Data
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be fulfilled</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Response should be an array of tags</sub><br>
##### `AddChatResource.unit.test.js`
###### Add Chat Data to DB using Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should add a chat resource</sub><br>
##### `EditChatResource.unit.test.js`
###### Edit Chat Data to DB using Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should edit a chat resource</sub><br>
##### `GetChatResource.unit.test.js`
###### Get Chat Data from DB using Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should get chat resource</sub><br>
##### `GetChatsResource.unit.test.js`
###### Get Chats Data from DB using Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be fulfilled</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should get chats data</sub><br>
##### `GetMessagesResource.unit.test.js`
###### Get messages referenced to chat
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should get messages data</sub>
##### `GetSenderResource.unit.test.js`
###### Get Message Sender Data using Promise
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Module should be promisified</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should be rejected</sub><br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> Should get sender resource</sub>
##### `AddEventResource.api.test.js`
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> Tests invalid because of oAuth - Needs API testing using Postman</sub><br>
##### `FBAuth.api.test.js`
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> Tests invalid because of oAuth - Needs API testing using Postman</sub><br>
##### `GetEventResource.api.test.js`
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> Tests invalid because of oAuth - Needs API testing using Postman</sub><br>
##### Client
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> Tests invalid because of restructuring of Client Code - Testing on client has been done during coding and is tested using user tests</sub><br>

#### Application Modules Result
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/50/Yes_Check_Circle.svg/2000px-Yes_Check_Circle.svg.png" width="15"><sub> **56 Pass**</sub><br>
<img src="http://4.bp.blogspot.com/-3COrhYW7glE/UkxdoBarJfI/AAAAAAAAAwc/lgigiGxjObc/s1600/x_mark_red_circle.png" width="15"><sub> **4 Fail**</sub><br>