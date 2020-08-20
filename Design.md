# Design for "Lost Then Found"

The skill allows the user to save a short verbal description of where to find a particular "thing" that the user wishes to remember. Think of this skill as a "treasure map" of things important to remember where placed.<br/>

Here's an example of a dialog interaction between the user and Alexa running the "Lost Then Found" skill:<br/>

(1) User -> "open Lost Then Found"<br/>
(2a) The first time skill is run: Alexa <- "You have no found things. What do you want to catalog so you can find it later?"<br/>
(2b) After the skill is ran: Alexa <- "You have X found things. You can list them, get them, or remove them. What do you want to do?"<br/>
<br/>
(2a-1) User -> "Catalog my 'keys.'"<br/>
(2a-2) Alexa <- "Ok, where are your 'keys?'"<br/>
(2a-3) User -> "Under the couch."<br/>
(2a-4) Alexa <- "Ok, your 'keys' are under the couch. Do you want to catalog something else?"<br/>
(2a-5) User -> "No."<br/>
(2a-6) Alexa <- "Ok, don't forget to come back and ask where to find your things. Goodbye."<br/>
<END SKILL><br/>
<br/>
(2b-1) User -> "List things."<br/>
(2b-2) Alexa <- "You have two things to find. Keys. Pencil."<br/>
(2b-3) Alexa <- "What else would you like to do?"<br/>
(2b-4) User -> "Where are my keys?"<br/>
(2b-5) Alexa <- "Your keys are under the couch."<br/>
(2b-6) Alexa <- "What else would you like to do?"<br/>
(2b-7) User -> "Where is my pencil?"<br/>
(2b-8) Alexa <- "Your pencil is in the top left kitchen drawer."<br/>
(2b-9) Alexa <- "What else would you like to do?"<br/>
(2b-10) User -> "Remove pencil."<br/>
(2b-11) Alexa <- "Ok, removing pencil. Don't forget your pencil is in the top left kitchen drawer."<br/>
(2b-12) Alexa <- "What else would you like to do?"<br/>
(2b-13) User -> "Exit."<br/>
(2b-14) Alexa <- "Ok, don't forget to come back and ask where to find your things. Goodbye."<br/>
<END SKILL><br/>
<br/>

