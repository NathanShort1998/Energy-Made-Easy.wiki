# Unit Tests
## 1. User Credentials

An object in this case is the entry into the _projectusers_ table in the database. Instead if each piece of data, I've chosen to use whole entries, as this speeds up testing since several pieces of data are often associated together. CreateAccount(), Login(), GetInfo(), GeneratePage(), and PrintPage() are the functions dealing with user's personal information.

CreateAccount() test cases:
* Inserting accurate/intended input 
* Inserting incomplete creds; missing inputs (first name, last name, etc.)
* Inserting invalid inputs (numbers in place of strings, strings in place of numbers, etc.)
Output for _accurate_ information should be:
* A user's account being created in the database, no errors being thrown
Output for _inaccurate_ information should be:
* Error should be thrown describing if the inputs are invalid

Login() test cases:
* Checking wrong information (username/password) during Login
* Checking correct information (username/password) during Login
Output for _correct_ login info:
* User is taken to the Account page
Output for _incorrect_ login info:
* Error is thrown telling the user their username/password is incorrect

GetInfo() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly
Correct output should be:
* Pages loading correctly and displaying exactly what the user entered in a readable way
Erroneous output should be:
* The page will not load correctly, leading to excluding information. 

GeneratePage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly
Desired output:
* Page loading competely and displaying information accurately
Erroneous output:
* Page will not load or will display incorrect information

PrintPage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly
Desired output:
* Page being saved in a visually pleasing way with all information displayed visually appealing
Erroneous output:
* Page loads with missing information or disproportionate sizing

## 2. Project Information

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
# System Tests
# User / Customer Tests
# Performance Tests