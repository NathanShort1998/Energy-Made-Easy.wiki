# Unit Tests
## 1. User Credentials

An object in this case is the entry into the _projectusers_ table in the database. Instead if each piece of data, I've chosen to use whole entries, as this speeds up testing since several pieces of data are often associated together. CreateAccount(), Login(), GetInfo(), GeneratePage(), and PrintPage() are the functions dealing with user's personal information.

CreateAccount() test cases:
* Inserting accurate/intended input 
* Inserting incomplete creds; missing inputs (first name, last name, etc.)
* Inserting invalid inputs (numbers in place of strings, strings in place of numbers, etc.)

Login() test cases:
* Checking wrong information (username/password) during Login
* Checking correct information (username/password) during Login

GetInfo() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

GeneratePage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

PrintPage() test cases:
* Checking if intentionally correct information is displayed correctly
* Checking if intentionally incorrect information displays incorrectly

## 2. Project Information

For these tests, project information includes the project ID, username, project name, and hours_of_sun. These tests require a user's profile to be made. This means that all these test cases should be tested with the various conditions of the User Credentials. This information is used in the following functions: GeneratePage(), CreateProject(), AddPanel(), RemovePanel(), Calculate(), and PrintPage(). All of these functions operate using a little automatically generated information based on the User's Credentials, except for the project's name and hours_of_sun.

GeneratePage() Calculate(), and PrintPage() test cases:
* Changing the name in the Project Editing page to a valid name (one word, capital & lowercase letters, etc.)
* Changing the name in the Project Editing page to an invalid name (starts with a space, has spaces, numbers, symbols, blank)
* Entering a valid number for hours_of_sun (0 < input < 24, input has up to 2 decimal places)
* Entering an invalid number for hours_of_sun (a string, symbols, blank, spaces, letters, numbers with more than 2 decimals)

# Component Tests
# System Tests
# User / Customer Tests
# Performance Tests