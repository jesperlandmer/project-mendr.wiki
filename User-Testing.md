
#### User Testing Directives

###### Test Subject: Andreas De Boer

<sub>**Starting URL:** <br>https://138.68.95.202/ || ngrok development server provider</sub><br><br>
<sub>**Introduction:** <br>Let independent user test all the application features. The tasks will guide the user step by step, and ask some questions to the user what could be improved. There also a conditional to judge if each step is successful. All user tests will be performed on Google Chrome.</sub><br><br>
<sub>**Precondition:** <br>The application has development-mode set off in facebook oauth handling. There are existing events.</sub><br><br>
<sub>**Tasks:** <br></sub>
<sub>**1.** Visit starting URL. What happens if you don't allow sharing location? What happens if you do? Does everything seem to be loaded accordingly(conditional). Look at the front page for 5 seconds, and then look away. What to you remember from it?</sub><br><br>
<sub>**2.** Login by pressing "Login With Facebook". Is the login successful(conditional)? Are you redirected to the application?(conditional)</sub><br><br>
<sub>**3.** When in the application, can you see your Facebook profile info being used somewhere? Is your profile picture shown in the navigation-menu?(conditional)</sub><br><br>
<sub>**4.** When on initial redirect in application(map), does the map load accordingly?(conditional) Can you see any nearby events? If not, can you find any other events on the map?</sub><br><br>
<sub>**5.** Go to create activity(Plus-icon), and fill in the form. Where you able to fill in the form accordingly? Did you hit any issues? Now submit your newly created event, is it created and viewed on the map?(conditional)</sub><br><br>
<sub>**6.** Go to your created activity either by pressing on it in the map, searching for it or find it in the nearby-list. Does the activity information page load accordingly?(conditional) How does the activity definition-page look like? Are you finding the requested information about the activity, or are you missing something?</sub><br><br>
<sub>**7.** Stay on your created activity and try editing it. Fill in the form with one changed value, and submit the update. Visit the activity again - is the activity data updated?(conditional)</sub><br><br>
<sub>**8.** Go to the chat(Chat-icon) page. Can you find a chat with the same title as your created activity?(conditional)</sub><br><br>
<sub>**9.** Go back to your created activity and try deleting it by pressing cancel event. Search for your created activity on the map, searching for it or finding it in the nearby-list. Can you find it or is it gone?(conditional)</sub><br><br>
<sub>**10.** Find another activity that you haven't created. Open the activity information by pressing the activity, and try joining the activity by pressing "Join". Are you redirected afterwards?(conditional) Is the participant-number updated?(conditional) Is there now a button with the text "Cancel" on it?(conditional)</sub><br><br>
<sub>**11.** Go back to the chat page, and find yourself in the chat room in your newly joined activity. Try sending a message. Is it shown in the chat?(conditional) You'll now get a chat message from another user that are participating the event. Are you receiving the message?(conditional)</sub><br><br>
<sub>**12.** Go back to the newly joined activity and press "Cancel". Is the participant-number updated?(conditional) Is there now a button with the text "Join" on it?(conditional)</sub><br><br>
<sub>**13.** Go to the search page(Search-icon), and search for an activity by title, address or tags. Do you find any result?(conditional)</sub><br><br>
<sub>**14.** Go to your profile info(fb-profile-pic). Is you facebook profile info found on the page?(conditional) How does the profile page look? Is it appealing?</sub><br><br>
<sub>**15.** Press on the log-out button(door-out-icon). Are you redirected to the home page?</sub><br>

#### User Testing Result

<sub>**1.** Allowed sharing of location. First experienced geolocation error. Second time worked fine. Then did not allow sharing. Got geolocation error. After looking for five seconds I remember people in the sunlight. I remember the color green. Everything seemed to load accordingly.</sub><br><br>
<sub>**2.** The login was successful. I was redirected to the application. </sub><br><br>
<sub>**3.** I can see my profile picture in the left corner.</sub><br><br>
<sub>**4.** The map loads accordingly. I can see events on the map.</sub><br><br>
<sub>**5.** The form took some time to load. Had to restart app. Form felt very straightforward and easy to complete. The activity appeared on the map.</sub><br><br>
<sub>**6.** The activity information page took some time to load but loaded accordingly. It displays all the relevant information. Can't press on time, calender or participants tough.</sub><br><br>
<sub>**7.** The activity information was changed to the edited values.</sub><br><br>
<sub>**8.** Yes, it seems like I'm in some kind of chat. There is a chat with the same title as the activity I created.</sub><br><br>
<sub>**9.** It seems like the activity I cancelled is gone. Can't find it anywhere.</sub><br><br>
<sub>**10.** Yes, I'm redirected to the activity page. The participant number has gone up with 1 more. There is a button in the bottom which says "cancel".</sub><br><br>
<sub>**11.** Can't type anything in the input, so can't send chat message. Did receive chat message from other user.</sub><br><br>
<sub>**12.** Went back to the activity, and the bottom buttons were shown strangely. Both "cancel" and "join" button were shown. Were able to cancel the event.</sub><br><br>
<sub>**13.** Yes, i found results when searching for title, address and tags</sub><br><br>
<sub>**14.** It looks appealing, but maybe a bit too much distance from the left side. No value seem to be correct</sub><br><br>
<sub>**15.** Yes, I'm back on the home page and seem to be logged out</sub><br><br>