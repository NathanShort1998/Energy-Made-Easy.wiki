# Unit Tests
## User Credentials

An object in this case is the entry into the _projectusers_ table in the database. Instead if each piece of data, I've chosen to use whole entries, as this speeds up testing since several pieces of data are often associated together. CreateAccount(), Login(), GetInfo(), GeneratePage(), and PrintPage() are the functions dealing with user's personal information.

### 1. CreateAccount() test cases:
* Inserting accurate/intended input 
* Inserting incomplete creds; missing inputs (first name, last name, etc.)
* Inserting invalid inputs (numbers in place of strings, strings in place of numbers, etc.)

Output for _accurate_ information should be:
* A user's account being created in the database, no errors being thrown

Output for _inaccurate_ information should be:
* Error should be thrown describing if the inputs are invalid

### 2. Login() test cases:
* Checking wrong information (username/password) during Login
* Checking correct information (username/password) during Login

Output for _correct_ login info:
* User is taken to the Account page

Output for _incorrect_ login info:
* Error is thrown telling the user their username/password is incorrect

### 3. GetInfo() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

Correct output should be:
* Pages loading correctly and displaying exactly what the user entered in a readable way

Erroneous output should be:
* The page will not load correctly, leading to excluding information. 

### 4. GeneratePage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

Desired output:
* Page loading competely and displaying information accurately

Erroneous output:
* Page will not load or will display incorrect information

### 5. PrintPage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

Desired output:
* Page being saved in a visually pleasing way with all information displayed visually appealing

Erroneous output:
* Page loads with missing information or disproportionate sizing

# Project Information

For these tests, project information includes the project ID, username, project name, and hours_of_sun. These tests require a user's profile to be made. This means that all these test cases should be tested with the various conditions of the User Credentials. This information is used in the following functions: GeneratePage(), CreateProject(), AddPanel(), RemovePanel(), Calculate(), and PrintPage(). All of these functions operate using a little automatically generated information based on the User's Credentials, except for the project's name and hours_of_sun.

GeneratePage() Calculate(), and PrintPage() test cases:
* Changing the name in the Project Editing page to a valid name (one word, capital & lowercase letters, etc.)
* Changing the name in the Project Editing page to an invalid name (starts with a space, has spaces, numbers, symbols, blank)
* Entering a valid number for hours_of_sun (0 < input < 24, input has up to 2 decimal places)
* Entering an invalid number for hours_of_sun (a string, symbols, blank, spaces, letters, numbers with more than 2 decimals)

Desired output should look like:
* Numbers being accepted by the database or throwing accurate errors

Erroneous output: 
* The system accepts incorrect/erroneous values.

# Component Tests
Testing whole components is relatively easy to do. Controlling what we put in as inputs and how we interact with the system, we should expect a specific outcome to occur.

Parameter Interfaces:
The Create Account page and Project Editing page are the two pages where parameters required to be checked when entering information into the database. One could argue that the login page is as well, but nothing is being written into the database.
*Testing with new users will allow me to test how intuitive the input values are.
*Putting erroneous inputs for different inputs will show me where my code breaks, and where more error proofing is needed.

Completely clearing the database and using isolated data entries will allow me to check that at each step of the process that the same information is received on each page. 

# System Tests
1. I intend to insert a large amount of information into the different relations in the database as to simulate large-scale use, and then test if the system is able to present the correct data regardless of the size of the database.
2. I will develop use-case situations that will test as many situations as possible to assure that the system is working as intended. These are a few examples of ideas I've come up with to test all aspects of the system:
* User creates account
* User creates account and logs in
* User creates account, logs in, creates new project
* User creates account, logs in, creates new project, and saves one panel going to the print screen
* User creates account, logs in, creates new project, and saves multiple panels, going to the print screen
* User creates account, logs in, creates new project, and saves the PDF to their system
* User logs into their pre-made account
* User logs into their pre-made account and creates a new project
* User logs into their pre-made account, creates a new project, and saves one panel by going to the print screen
* User logs into their pre-made account, creates a new project, and saves multiple panels by going to the print screen
* User logs into their pre-made account, accesses a previously made project, and saves one panel by going to the print screen
* User logs into their pre-made account, accesses a previously made project, adding/ removing several panels, and saves one panel by going to the print screen
* User logs into their pre-made account, accesses a previously made project, and saves multiple panels by going to the print screen
* User logs into their pre-made account, accesses a previously made project, adds several panels, removes several panels, and saves multiple panels by going to the print screen
* User logs into their pre-made account, deletes a project
* User logs into their pre-made account, accesses a pre-made project, calculates the project's output, and saves the PDF summary to their computer.


# User / Customer Tests
These are the steps I will use to check that the entire system in functioning as intended:
1. I will check that data is being sent properly by following along with users (as they first experience the program) in the database to make sure the data is being assigned correctly.
2. I will take notes on how the user THINKS the system functions and responds to see if there is a common thread. For example, if they feel that an input field is not clear on what can or can not go in it, I'll know I need to add an explanation in the system.
3. I could ask someone who is familiar with the system and someone who is not familiar with the system to perform specific actions to test how intuitive the system is.

I plan to have the test users perform the following list of actions to test the requirements of the system:
1. Create an account from the Create Account page.
2. Attempt to log in with an incorrect password
3. Log in to your account with the correct password. 
4. Select the "Create new project" option and then the "Edit selected project" button.
5. Enter the following inputs in the order they appear: 10, *First Name*, *Last Name*, 1,000, 150, 150, 100, 100, "Meters"
6. Click the "Calculate" button
7. On the screen with the calculations, click the "Print Page" button in the top right corner.
8. Click the "back" arrow twice to go back to the account page with the list of projects.
9. Click the pre-existing project "Columbus" 
10. Add any number of panels with various information in the input fields.
11. Click the "Calculate" button.
12. Log out

# Performance Tests
1. To test the stress limit of the system, I plan to simultaneously submit large amounts of panels to be saved to the database at one time. This will require multiple machines and users to input potentially hundreds of lines of panels to stress the system as much as possible. 
2. There is not much I can plan for when it comes to connectivity issues. I can test the system's response to sudden connection loss by forcing a restart or shutdown while the queries are being processed to see how it handles the sudden drop.
3. I plan to populate the project table with hundreds of projects for dozens of users with hundreds of panels for each project. I will then call the a random project to see if the system can handle a call requiring a lot of searching through memory in the database. This may require putting an index on the Project_ID attribute in the project and panel tables.

 