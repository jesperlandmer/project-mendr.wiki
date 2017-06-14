# Title
<sub>Mendr - A web application dedicated for activities</sub>

# Abstract
<sub>The aim of this project was to learn and understand the process of system development & enhancement. This report presents the work of a web application called Mendr, and in the following text you'll take part in the writers positive and negative experiences developing this system. Also, I'll take you through the process from a mere project vision to a fully scalable system, as well as how the application currently works, and what the future may hold.</sub>

<sub>The assignment is part of the [Web Developer Program](https://coursepress.lnu.se/program/webbprogrammerare/) at [Linneaus University](https://lnu.se/), with course code 1DV430.</sub>

# Introduction

<sub>The mission was to develop and start the production of an application that offers and presents the user to location-based activities - created by other users. The vision is a widespread application that brings people together through activities and interests. Maybe you're abroad, and want to meet up with locals? Or maybe you're in the park with friends and need two more players for the football game? The application offers a way to invite people to different activities,
 and present events near your location.</sub>

<sub>To use the application, you need to login using Facebook authorization. The application uses Facebook profiles to authenticate real people and keep what I believe is some sort of quality check. A user is able to view activities presented on the map, but also search for activities in the advanced search page, or view the nearby activities list shown in the right sidebar. The user is able to join presented activities, or host her/hes own events. There's also a profile page on which the user information and activity on the application is presented, and a chat page which brings the activity participants to a common chat room.</sub>

Home                       |Profile 
:-------------------------:|:-------------------------:
<a href="http://i.imgur.com/IaqDBFH.jpg"><img src="http://i.imgur.com/IaqDBFH.jpg" width="500"></a>  |  <a href="http://i.imgur.com/GhVqN7F.png"><img src="http://i.imgur.com/GhVqN7F.png" width="500"></a>
**Map**                       |**Chat** 
<a href="http://i.imgur.com/AAEotJw.png"><img src="http://i.imgur.com/AAEotJw.png" width="500"></a>  |  <a href="http://i.imgur.com/Z4EfPNH.png"><img src="http://i.imgur.com/Z4EfPNH.png" width="500"></a>
**Add/Edit Activity**                       |**Activity Page** 
<a href="http://i.imgur.com/hSTpOil.png"><img src="http://i.imgur.com/hSTpOil.png" width="500"></a>  |  <a href="http://i.imgur.com/LPm8xVd.png"><img src="http://i.imgur.com/LPm8xVd.png" width="500"></a>

<sub>The application is developed in the run-time environment [Node.js](https://en.wikipedia.org/wiki/Node.js), and therefore the executing server-side code has been [JavaScript](https://www.javascript.com/) along with [Express](https://expressjs.com/) for server-side handling. For persistent data handling, [MySQL](https://www.mysql.com/) has been used together with Node.js. Maybe a controversial combination(using [MongoDB](https://www.mongodb.com/) as the persistent data handlar combined with Node is usually standard), but it was worth giving it a shot. On the client side, I used the up & coming javascript framework [Vue.js](https://vuejs.org/). Therefore, I guess you could say I had some sort of custom web service stack being MEVN ([MySQL](https://www.mysql.com/), [Express](https://expressjs.com/), [Vue.js](https://vuejs.org/), [Node.js](https://en.wikipedia.org/wiki/Node.js))</sub>

<sub>The work flow has been characterized by a custom [SCRUM](https://sv.wikipedia.org/wiki/Scrum) process, logging current & upcoming iterations, keeping a regularly updated backlog, and having tutor meetings every monday. One iteration reflects a weeks work, where the action and estimated/actual time has been logged.</sub>

# Positive Experiences

<sub>I've always been a fan of structure & order, and therefore, when documenting the project, I had a blast. I stumbled on some documentation structures that didn't work well in the beginning, but after learning about Githubs own project helpers(issues, projects), the work went a lot smoother. I really enjoyed structuring and following the custom SCRUM-process, as it really helped directing your work and keeping track of the project.</sub>

<sub>I also enjoyed how much this project taught me about just that - projects. I've always had this idea in my mind that you could easily create an application, add some cool features, and be done with it. This project really taught me that it isn't always as easy as it seems. Each implementation must be tested for a ton of things, and you can't just throw new cool features at your application, and hope for the best. I learned that with patience and structured programming, evaluating every possible outcome, you could achieve much higher quality. Unfortunately, this was a lesson I learned late in the process.</sub>

<sub>I was also really happy about the design of the application. I found inspiration in other social media apps, but put a completely own signature on the whole site and brand. That is probably the highest accomplishment of the application.</sub>

# Negative Experiences

<sub>In the beginning I enjoyed writing the application in JavaScript. It's a language I'm used to, and I know most features. Though, when building a larger application than a simple BlackJack game, I came to realise that JavaScript can be quite messy as well as not very specific with errors, sometimes leading to an unnecessary long implementation. The asynchronous nature also didn't work well with some of the APIs, and can too lead to quite some messy code. Maybe it's the programmer and not the language who's to blame, but it still led to a bad experiences in a lot of situations.</sub>

<sub>Another negative experience was working with MySQL and Javascript. It felt like I just reinvented the wheel when setting upp callbacks using MySQL, when I might as well just use MongoDBs NoSQL standard instead. It ended up taking a long time developing and testing the MySQL-modules, when I could have more easily just used MongoDB's methods.</sub>

<sub>Also, using Vue.js along with Google Maps API is not something I would recommend. I would probably not recommend using the Google Map API at all if the map is the main feature. It is really unwelcome to modify the map and it's info windows, as well as implementing own map features. The Map API loads about 2 seconds later than anything else, screwing up the DOM process. I also ended up spending hours using a Vue-component to set up the map, which was very poorly documented. I had to really dig in to the Vue-component to modify it for the applications needs - something that led to hours of unnecessary and ineffective work.</sub>

<sub>Because the application is location based, the application is sometimes really slow. When you've got a bad internet-connection, the loading almost never stops. This is either because the geolocation data is fetched really slowly using the Google Map API, or that the implementation is too messy and inefficient. The long loading process also made the testing process much harder as well as lowering the user experience.</sub>

<sub>The last negative experience is that I didn't really finish my application in the sense I wanted. There is still some left out features, that I didn't have time to implement. Ridiculous bugs, and time spent on testing, broke the time schedule for the last iterations. If I'd had maybe one more week, the rest of the requirements would be implemented.</sub>

# Future

<sub>For future implementations, this application would need some more handling of the activities. There is an "expiry date" for each activity, but right now, and expired event can only be removed by the host, and not when it expires.</sub>

<sub>There should also be more possibilities for the end user. The profile page should present a feed of recent activity on the application("Jesper just joined Karins event" or "Jesper just got the badge Football Legend"). There should also be possibilities to earn badges when participating in different events, and a rating system where you rate the host and the participants.</sub>

<sub>I believe this application could be a success with some further increments, and higher quality efficiency/standard. To ensure a higher quality of the application, you would probably need more programmers to work on it tough. Maybe I'll gather up a few interested programmers, and continue developing the system.</sub>

# Summary

<sub>The project has been quite an experience, learning more about how a system is developed and established. I didn't quite reach my end goal vision; the rating & badges-function and profile page didn't quite live up to the vision I had. I didn't have time to establish a native version of the application either. But I believe I took on more than one can manage for this short period of time, and that's why I didn't quite reach the system goals that was set.</sub>

<sub>All in all, I'm happy about the project. Even tough, the end product didn't quite live up to my expectations, the implementation, documentation and the testing went pretty good, and I feel much more fitted to establish an application in the future.</sub>