# Welcome to the Lucy wiki!

## For the second phase we have done the following:

3.5 Set up application in the test environment, available at Heroku: [Lucy](lucy-messaging.herokuapp.com)

3.6 [Project plan](https://github.com/PriitPaluoja/Lucy/wiki/Project-Plan)

2.3 [Facebook authentication](https://github.com/PriitPaluoja/Lucy/tree/master/core/src/main/java/authentication/facebook)

1.1 Saving data to [database](https://github.com/PriitPaluoja/Lucy/wiki/Database)

1.2 [Retrieving](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/java/data/DatabaseManager.java) and displaying data from database

1.3 Retrieving and [displaying](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/java/ChatWebSocketHandler.java) aggregated data from database

1.8 User is directed to main page after login

2.1 Data push (WebSocket)

1.4 JavaScript is used for making changes in the web page in response to user's actions 

2.8 [Multilingual user interface](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/public/js/languages.js)

2.4 AJAX utilization: Authenticate with Facebook (by clicking the Facebook login button) on /login page. A user access token is requested from Facebook and this token along with the user's Facebook ID is sent to Lucy's webserver via a XMLHTTPRequest (fb_login.js) where the token is validated. No data is sent back to the client, client uses only the HTTP response code to act appropriately.

## For the third phase we have done the following:

2.7 Using [XML](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/db.xml) to store application data in class [DatabaseManager](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/java/data/DatabaseManager.java)


Best practices: now data is being inserted into the database via procedures. For that a procedure "insert_person" and "insert_sent_message" has been created. They are being used in class [DatabaseManager](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/java/data/DatabaseManager.java) by methods insertPersonIntoDb and insertSentMessageIntoDb. 


2.5 Added Google Maps to [Lucy](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/public/map.html) (it can be accessed from the main page).


1.5 Asynchronous JavaScript loading in [index.html] (https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/public/index.html) (lines 8-11)


1.6 Interactive help by jQuery tooltips in the main page


2.9 Authentication is now mandatory


1.9 Now using [CDN] (https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/public/js/cdn.js) for loading jQuery

Window sizes are fixed and Lucy should now conform to WCAG 2.0 AA standard. 

## For the fourth phase we have done the following:
Fixed Facebook-related HTML validator errors in login.html, refactored and prepared code for adding new functionalities, started implementing a system for managing users' contacts, improved and refactored front-end code.

## For the fifth phase we have done the following:

For this phase we focused on implementing functionality. We have successfully added the ability for the user to change Lucy's theme, see message history dynamically, see people who have contacted with them and for every incoming message see the location wherefrom the message was sent.

As of this phase we have implemented:

1) Sending and receiving messages

2) Seeing message history

3) Changing Lucy's theme

4) Showing the location wherefrom an incoming message was sent

5) Seeing contacts who have sent messages to us.

## For the sixth phase we have done the following:
3.2 [Limiting the number of requests & other optimizations](https://github.com/PriitPaluoja/Lucy/wiki/Optimizing-Lucy)

3.3 Automated tests. At the time of the commit the following report was generated: [results.pdf](http://kodu.ut.ee/~ppaluoja/lucy/report/results.pdf)
To use automated tests: 
* Download repository
* Add email address where to send report into [mail.xml](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/resources/mail.xml) (under receiver)
* Run testLucy() in [TestFunctionality.java](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/test/TestFunctionality.java)
* If you prefer to save report locally then uncomment line 149 and comment line 148 in [TestFunctionality.java](https://github.com/PriitPaluoja/Lucy/blob/master/core/src/main/test/TestFunctionality.java)

3.4 [Load tests](https://github.com/PriitPaluoja/Lucy/wiki/Load-tests)


## Validator errors

1. The CSS validator gives errors with function calc() which appears to be a bug in the validator: https://www.w3.org/Bugs/Public/show_bug.cgi?id=18913 We are using the calc() function with correct syntax and the bug indicates that the function is not supported by the validator.
