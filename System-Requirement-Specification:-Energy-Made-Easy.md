# Project Proposal: Energy Made Easy
### Nathan Short

# 1. Introduction 
## <u> System Overview </u>
The purpose of this system is to help make renewable energy options more understandable. Likely users of the system might be Civil Engineers, Architects, or Contractors building any type of building, complex, or energy farm. Other potential users be individuals who wish to better understand renewable energy, do research, or plan their own personal renewable energy system. The goal of this project is to deliver a functional application to evaluate the concept of this project.

## <u> Human Resources </u>
Potential users, customers, and domain experts. I will contact some select friends of mine as potential users to test the system. They may not have an interest in the topic, but would be willing to fill the role of users or clients. I do not know of any domain experts I could or need to contact.

# 2. User Requirements
## <u>User Objectives</u>

### <i> Must haves: </i>
* Must have an easy-to-read format/structure
* Must be able to enter variables (volts, wattage, cost, size, etc.) easily
* Must be able to add new panels
* Must be able to remove undesired panels
* Must have clear instructions on how to use the tool
* Must be able to have multiple projects per person
* Must have a secure login system for organization

### <i> Like to haves: </i>
* Create a savable PDF report that the user can save to their device or email to themselves.

## Similar System Information
This system will be hosted on the MVNU C.S. server, but most of the functionality will be host-sided. The only other system this program will interface with is the Database on the server. This is necessary to support the project-saving functionality.

## User Characteristics
This system’s user community will include everyone from novice hobbyists to civil engineers designing solar farms. The system will require very little knowledge of computer systems, but will require base-knowledge of solar panels and electricity. Therefore, one of the features will be a guide explaining how to use the site, and what it does.

# 3. Functional / System Requirements
1. Users will make an account
i.	Description – New users will be required to create a profile/account.
ii.	Inputs – Email, Fname (first name), Lname (last name), User_Name, Password.
iii.	Outputs – The database will have a new entry in the Users table.
iv.	Criticality – High criticality. This is required to keep projects from being seen by the wrong users.
v.	Risks – If a user tries to make an account without any of the input fields, then this will simply not work. I can make every input field (when creating an account) required.
vi.	Dependencies with other Requirements – This requirement will be independent of the others. This is foundational for all others to function.

2. Create a new project
i.	Description – Users will be able to create a new project to keep different construction plans separate.
ii.	Inputs – Project_Name.
iii.	Output – A new entry in the Project table in the Database. Each entry will also be given a Project_ID.
iv.	Criticality – This requirement has a high criticality. 
v.	Risks – If the user does not enter a project name, or an invalid name, this could keep the new project from being created. I could inform users what is acceptable. I can also check their inputs and keep them from using invalid names.
vi.	Dependencies with other Requirements – This requirement needs the ‘Account’ requirement to be functional.

3. Loading a saved project
i.	Description – Returning users will be able to retrieve previous projects from the database.
ii.	Inputs – Project_ID.
iii.	Output – The system will display all the entries with the corresponding Project_ID in the Panel table.
iv.	Criticality – This has extremely high criticality. Without being able to retrieve previous projects, the quality of life for users would be so low, they may not return.
v.	Risks – If the system cannot load previous saves, it would make users re-enter all the panel information every time they want to leave and come back to that project. I can make sure the Project_ID exists, as well as if there are any entries in the Panel table.
vi.	Dependencies with other Requirements – This requirement needs the ‘Account’ feature working. All data in the database needs an associated account to be inserted whatsoever.

4. User adds a new entry for panels 
i.	Description – The user clicks a button with the “+” symbol on it to enter new information into the database.
ii.	Inputs – A single mouse click.
iii.	Output – There will be a new panel entry container.
iv.	Criticality – Extremely high criticality. This is what will allow users to enter more than one panel into a project.
v.	Risks – If this does not work, then the usefulness of this tool is gone. I can make sure this button works well.
vi.	Dependencies with other Requirements – This requirement needs the ‘Account’ requirement to be functioning. Each panel entry requires information derived from the user’s account.

5. User removes a panel entry
i.	Description – A user can hit a button with the “-” symbol that will remove a particular panel entry
ii.	Inputs – A click of the mouse.
iii.	Output – The panel entries will have one less entry in the array.
iv.	Criticality – Medium criticality. This would raise quality of life, but there are ways to work around this.
v.	Risks – If this does not work, there would be many unnecessary entries. I can make sure this button is refined to make sure there are not any hiccups.
vi.	Dependencies with other Requirements – This requirement does not have a foundational requirement.

6. User hits “Calculate”
i.	Description – Once the user wants to receive a report of the panels currently entered on screen, the user will hit a clearly titled “Calculate.”
ii.	Inputs – A click of a button, the array of current panel entries, number of hours of sunlight in the project’s area.
iii.	Output – A report of the amount of electricity calculated, including Kilowatt hours, number of panels, amount of money the electricity is worth.
iv.	Criticality – Extremely high criticality. This is literally the entire point of this project.
v.	Risks – Incorrectly input variables, missing variables, incorrect calculations.
vi.	Dependencies with other Requirements – This requires the ‘Account’ requirement to be working as well as the ‘New Project’ requirement 

7. Savable PDF file
i.	Description – When the report is generated, the information is displayed in a PDF file which the user can save to their device, or sent to their email.
ii.	Inputs – Calculations from the “Calculate” function, the user’s email.
iii.	Output – A filled out PDF document displaying all the information related to the current project.
iv.	Criticality – Medium criticality. This is not mission-critical, but this would also make quality of life much better for users.
v.	Risks – Inaccurate coding, overwhelming amounts of data being put into the report.
vi.	Dependencies with other Requirements – The ‘Account’, ‘Create Project’, ‘Adding Entry’, and ‘Calculate’ requirements are all foundational to this requirement.

8. Deleting a project
i.	Description – Users will be able to view all their projects, and have a “Delete” option to remove that project from the database.
ii.	Inputs – User information and a click from the user.
iii.	Output – The database is updated to remove all the entries related to the unwanted project. I also will 
iv.	Criticality – Medium to low criticality. This is just to keep the database cleaned out.
v.	Risks – The code could have the wrong index in an array and remove the wrong project from the list of projects the user has access to.
vi.	Dependencies with other Requirements – This requires the ‘Account’ requirement working to be able to access the correct project names, indexes, etc.






