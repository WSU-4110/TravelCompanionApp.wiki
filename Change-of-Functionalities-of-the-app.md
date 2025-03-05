Effective 2-28-2025
With the last update we made on creating registration pages for the various categories, we intended to display, we have made a switch from what we intended on doing

## Change of User Authentication
-We planned initially with user authentication with AWS Cognito. After meetings with our team, we found out that provisioning such a thing as well as setting up the environment needed was unfeasible and unnecessary due to all the implications and various access tokens needed across multiple applications. After discussion with our team, we chose to stick to simple localStorage and user authentication through there

## Storage Change
-We initially planned on storing the data on Amazon DynamoDB. This too, after a meeting with our team, proves to be unfeasible as well as unnecessary. This would have a multitude of applications required through multiple virtual environments, and to connect the database long with the login and then from the authentication in Cognito communicate with the database if the user was logged in or not would be extremely tedious and unnecessary. We then wanted to store the data on SQLite. After another meeting, we decided that it would be best if one person stored the data on localStorage, and if needed we could scale up with SQLite if needed.  We have decided to switch to localStorage which complements well with the JavaScript functions we have made.

## Change of inputting/retrieving data
-With getting the user data and inputting the user data, we planned on using SpringBoot. We were all familiar with Java, so we thought that it would be a good idea. We realized quickly that to set up the environment and configuring what was needed for SpringBoot was a lot of work and not allowing us to focus on our main goal of having a functional application. After the meeting with our team, we decided that Springboot would be unnecessary as inputting and retrieving the data could be easily done through JavaScript functions by working alongside LocalStorage.
