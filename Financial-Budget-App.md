### ITR 1

For the Iteration 1 submission, we've added 5 different features based on the user story given to use in our meeting with the client.

These features are:
1. The ability to log money and income on different dates
2. The ability to categorize income and spending
3. The ability to view a transaction log of all income and expenses
4. Automatic reminders if the user is spending too much money for the month/week
5. The ability to set up weekly/monthly budget limits and saving goals

**1. The ability to log money and income on different dates**

For this feature, the user will be able to log their income and money on different dates by clicking on the calender to open it up and then clicking on a date to select it. Then they will be able to type in the amount of money and choose either if it is an income or expense before clicking the "log transaction" button to log it. All of this will then be logged onto an SQL database.

**2. The ability to categorize income and spending**

On the same tab/panel as the previous feature, users will be able to select the category when the click on the drop-down and click the category they want to log it as.


**3. The ability to categorize income and spending**

For this feature, users will be able to view all of their spending and their income. This data will be retrieved from the SQL database mentioned earlier where it pulls all of the data stored and displays it all on a table for the user to see.

**4. Automatic reminders if the user is spending too much money for the month/week**

For this feature, users will receive a notification when they are spending over their monthly/weekly budget that they set in the next feature mentioned. When a user logs their expenses and incomes, the program will calculate their balance and when it sees that their expenses are exceeding their income then it will notify the user in the form of an email that they are spending too much money.

**5. The ability to set up weekly/monthly budget limits and saving goals**

For this feature, users will be able to set their weekly/monthly budget. The users would be asked whether they are setting up a weekly budget or a monthly budget. Then they can enter an amount that they are allowed to spend for that month or week.


There's also a rough sketch of how all of the modules interact with each other include how some modules have dependencies with other modules in order for it to work. 

A log is also included where each member will log their progress and tasks that they've worked on for this iteration. This log will also include the group's meeting minutes. 

Then finally the group's planning document is also included where it mentions the group's vision statement of what we hope this app will become and how we will determine the success of it. This iteration's of the client's detailed user stories are included with the big 3 user stories as well.


### ITR2

We added new features: 
1. Log In and Registration with the revamped UI
2. Viewing the transactions in terms of graphs
3. Saving everything on the database
4. Unit tests

**1. Log In and Registration**

For the feature, since the UI has been revamped, the user can now log in with their email and password so that each database is saved within each account so that the specific account can only see their transactions. If the user does not already have an account they can register with their email and then a password to register an account.

**2. Viewing the transactions in terms of graphs**

In the analytics tab, users will be able to view all of their financial data in the form of graphs. They can see how much they are earning vs how much they are spending over time. All of this data is being pulled from the database we created.

**3. Saving everything on the database**

As part of iteration 2, we were required to implement a database for our app. In fact we have 2 tables setup for our app where 1 stores the user's email and password and 1 for all of their transaction. The table storing the user's email and password is for logging in where we compare the email and password to the email and password saved in the database to see if they are allowed to log in or not. The table of transactions is also specific to only associated account so if a new account is created then the table of transaction is empty since 1 table is associated to 1 account. The table of transactions is also used in the analytics tab where graphs are displayed based on the data pulled. 

**4. Unit Tests**

The last part was unit tests where integration tests were written to test all of the components working together and individual unit tests to assess if the individual components work.

**Too Add*

We will add the ability to read csv files but the development is delayed a bit because the code will not work properly at the moment but the feature will be implemented as soon as possible.

### ITR 3

**1. Financial Tips Section**

In iteration 3 we implemented a financial tips section where users can use it to improve their financial literacy, when the user clicks on the financial tip tab they can click on one of the 5 categories which will take to another page that contains a full list of financial tips related to the category.

**2. Xp Bar and Quest**

We also implemented a xp bar where users will be able to level up depending on how much xp they have. In order to obtain the xp they will need to do the quests in the quest tab. There are different quests based on the different categories, such as daily quests where the user can complete them daily to get xp, weekly quests where the user can complete them weekly and the special quest where they can only be done once. Each quest also has a progress bar where it helps the user identify their progress on that specific quest.

**3. Leaderboard**

From the previous feature of the xp bar and the user's level, we also implemented a leaderboard where users' can compete against other users to the top spot. It allows user's to compare their progress with other users as well.

**4. Quiz Section**

If the user wants to test their financial literacy, well they can because for this iteration we also implemented a quiz section. There are 6 different quiz categories for the user to choose from and if they pick a category then they will start the multiple choice quiz where each quiz has at least 5 questions. At the end of the quiz, the user can see how they did.

**5. User Profile and Password Update**

The user can click on the character icon on the top left if they want to view their profile. Here they will see their basic information of their account such as their email and the current password. If the user would like to change their password then they can set a new password. 





