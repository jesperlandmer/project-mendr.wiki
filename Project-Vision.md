### Introduction

<sub>I want to develop an application that brings a means to establish and join local activities with people in your local area. A new way of social networking, that will allow you to find new people and new things to do nearby. Want to play football, but no friends are available? … Want to hang out with people you haven't met before? … Or are you abroad, and want to connect with the locals? The application aims to fulfil this need by creating a web based environment that brings people together through activity and participation.</sub>

### Background

<sub>The Idea for this application came when I was out traveling and wanted to connect with the local residents, but wasn't sure how to go about it. I wanted to join the people playing football in the park or join the people drinking beer and playing pool. I found myself in a situation probably many of us have been in, where you want to approach strangers, but doesn't want to crisscross that social stigma attached to it.</sub>

<sub>It got me thinking of an application that simply stores and displays local activities, that invites everyone to join.</sub> 

<sub>Most people are interested in meeting new people and having new experiences, but todays avenues for doing so aren't always favourable. Because of the social stigma attached to approaching strangers, most of the new social interactions are through existing friends. But that can be quite limiting, considering the world is a smorgasbord of possible friendships and experiences to be had.</sub>

<sub>The application offers a way for people to come together through activity, participation and interest. </sub>

### Expected Audience

<sub>Young adults(18-35) who are looking for adventure and activities. Perhaps an audience who has an interest in exercise, or an audience who want to meet and connect with new people. The typical user is a 20-25 year old person who likes doing outdoor activities, like playing football in the public park, and needs one or two more players to join once in a while. Another typical user is a 18-30 year old person who is backpacking abroad and want to chat with locals by joining the people playing Kubb in the park.</sub>

### Market

<sub>Social networking channels is a growing industry with billions of users worldwide. As there are many channels already, this application tries to tackle the social networking competitors with a new angle. There are already successful dating apps where the end goal of the applications is to meet people in real life. This application aims to further develop that concept, but in a new way where the purpose is not to meet your next hookup, but rather meeting people based on their interest, perhaps starting a new friendship. I believe the market for this kind of application is huge since there are a growing demand for social communication apps as well as a growing knowledge about the importance of physical activity and new social interactions. </sub>

### Competitors

<sub>There are no competitor who presents this solution exactly, but there are a lot of indirect competitors that are involved in the social networking industry.</sub>

* <sub>[Facebook](https://www.facebook.com/)</sub>
* <sub>[Tinder](https://www.gotinder.com/)</sub>
* <sub>[Friendoapp](http://www.friendoapp.com/en/)</sub>
* <sub>[Zpotdrop](https://zpotdrop.com/)</sub>

<sub>These are some services who could indirectly provide the service that this application will provide, although none of them will be as niched as our idea, they have a strength in the large user base.</sub>

<sub>Friendoapp and Zpotdrop are the applications that resembles our idea the most. Though both of them focuses on presenting activities only between friends, and not between anyone in the local area.</sub>

### Features

<sub>The application is a location based service, that serves the end user a way to find nearby activities, host events, chat and meet other users. This is the next level of social media, where the aim is not to get people dating or creating chat groups with already existing friendships. The aim is to gather random people around mutual interests, and provide a way to get everyone involved and participate. A new way of bringing people together!</sub>

### Engineering

<sub>I will use the [Node.js](https://nodejs.org/en/) platform as the server-side environment, as well as Javascript for the client-side. [Socket.IO](https://socket.io/) and [Express.js](https://expressjs.com/) will be used as frameworks for an easier server side handling and client-server-communication. May also use [vue.js](https://vuejs.org/) as the frontend javascript framework.</sub>

<sub>Since the application will have a location-based UI, the [Google Maps API Web Services](https://developers.google.com/maps/web-services/overview) will be used to accomplish that. Also, as I want the app to be both web and native(first and foremost Android)-based, I'll need a way to connect to the hardware APIs, notifications etc. For this I will use [Phone Gap](http://phonegap.com/) and [Cordova](https://cordova.apache.org/docs/en/latest/guide/cli/) as well as using Android development tools with [Android Eclipse Bundle](https://developer.android.com/studio/install.html?pkg=adt) to turn my web based application to a native app for Android.</sub>

<sub>For scaling purposes, I will build a [MySQL](https://dev.mysql.com/doc/) database that will be connected to the [Node.js](https://nodejs.org/en/) platform. This is because it seems easier to reference users to stored data with MySQL(Although it is of course possible with MongoDB or some other solution, MySQL is something I've been wanting to use)</sub>