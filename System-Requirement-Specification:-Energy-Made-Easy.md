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
* Build project as a PWA.
* Must have an easy-to-read format/structure.
* Easy to enter variables (volts, wattage, cost, size, etc.).
* Able to add, remove, and edit panels.
* Must have a secure login system for organization.

### <i> Like to haves: </i>
* Create a savable PDF report that the user can save to their device.
* Must be able to have multiple projects per person.
* Clear instructions on how to use the tool.
* Can send recovery email in case users lose their password.

### <i> Wish-list: </i>
* Have a page with more information and statistics on solar panels.

## Similar System Information
This system will be hosted on the MVNU C.S. server, but most of the functionality will be host-sided. The only other system this program will interface with is the Database on the server. This is necessary to support the project-saving functionality.

## User Characteristics
This system’s user community will include everyone from novice hobbyists to civil engineers designing solar farms. The system will require very little knowledge of computer systems, but will require base-knowledge of solar panels and electricity. Therefore, one of the features will be a guide explaining how to use the site, and what it does.

# 3. Functional / System Requirements
## 1. Users will make an account

<b> Description </b> – New users will be required to create a profile/account.

<b> Inputs </b> – Email, Fname (first name), Lname (last name), User_Name, Password.

<b> Outputs </b> – The database will have a new entry in the Users table.

<b> Criticality </b> – High criticality. This is required to keep projects from being seen by the wrong users.

<b> Risks </b> – If a user tries to make an account without any of the input fields, then this will simply not work. I can make every input field (when creating an account) required.

<b> Dependencies with other Requirements </b> – This requirement will be independent of the others. This is foundational for all others to function.

## 2. Create a new project

<b> Description </b> – Users will be able to create a new project to keep different construction plans separate.

<b> Inputs </b> – Project_Name.

<b> Output </b> – A new entry in the Project table in the Database. Each entry will also be given a Project_ID.

<b> Criticality </b> – This requirement has a high criticality. 

<b> Risks </b> – If the user does not enter a project name, or an invalid name, this could keep the new project from being created. I could inform users what is acceptable. I can also check their inputs and keep them from using invalid names.

<b> Dependencies with other Requirements </b> – This requirement needs the ‘Account’ requirement to be functional.

## 3. Loading a saved project

<b> Description </b> – Returning users will be able to retrieve previous projects from the database.

<b> Inputs </b> – Project_ID.

<b> Output </b> – The system will display all the entries with the corresponding Project_ID in the Panel table.

<b> Criticality </b> – This has extremely high criticality. Without being able to retrieve previous projects, the quality of life for users would be so low, they may not return.

<b> Risks </b> – If the system cannot load previous saves, it would make users re-enter all the panel information every time they want to leave and come back to that project. I can make sure the Project_ID exists, as well as if there are any entries in the Panel table.

<b> Dependencies with other Requirements  </b>– This requirement needs the ‘Account’ feature working. All data in the database needs an associated account to be inserted whatsoever.

## 4. User adds a new entry for panels 

<b> Description </b> – The user clicks a button with the “+” symbol on it to enter new information into the database.

<b> Inputs </b> – A single mouse click.

<b> Output </b> – There will be a new panel entry container.

<b> Criticality </b> – Extremely high criticality. This is what will allow users to enter more than one panel into a project.

<b> Risks </b> – If this does not work, then the usefulness of this tool is gone. I can make sure this button works well.

<b> Dependencies with other Requirements </b> – This requirement needs the ‘Account’ requirement to be functioning. Each panel entry requires information derived from the user’s account.

## 5. User removes a panel entry

<b> Description </b> – A user can hit a button with the “-” symbol that will remove a particular panel entry

<b> Inputs </b> – A click of the mouse.

<b> Output </b> – The panel entries will have one less entry in the array.

<b> Criticality </b> – Medium criticality. This would raise quality of life, but there are ways to work around this.

<b> Risks </b> – If this does not work, there would be many unnecessary entries. I can make sure this button is refined to make sure there are not any hiccups.

<b> Dependencies with other Requirements </b> – This requirement does not have a foundational requirement.

## 6. User hits “Calculate”

<b> Description </b> – Once the user wants to receive a report of the panels currently entered on screen, the user will hit a clearly titled “Calculate.”

<b> Inputs </b> – A click of a button, the array of current panel entries, number of hours of sunlight in the project’s area.

<b> Output </b> – A report of the amount of electricity calculated, including Kilowatt hours, number of panels, amount of money the electricity is worth.

<b> Criticality </b> – Extremely high criticality. This is literally the entire point of this project.

<b> Risks </b> – Incorrectly input variables, missing variables, incorrect calculations.

<b> Dependencies with other Requirements </b> – This requires the ‘Account’ requirement to be working as well as the ‘New Project’ requirement 

## 7. Savable PDF file

<b> Description </b> – When the report is generated, the information is displayed in a PDF file which the user can save to their device, or sent to their email.

<b> Inputs </b> – Calculations from the “Calculate” function, the user’s email.

<b> Output </b> – A filled out PDF document displaying all the information related to the current project.

<b> Criticality </b> – Medium criticality. This is not mission-critical, but this would also make quality of life much better for users.

<b> Risks </b> – Inaccurate coding, overwhelming amounts of data being put into the report.

<b> Dependencies with other Requirements </b> – The ‘Account’, ‘Create Project’, ‘Adding Entry’, and ‘Calculate’ requirements are all foundational to this requirement.

## 8. Deleting a project

<b> Description </b> – Users will be able to view all their projects, and have a “Delete” option to remove that project from the database.

<b> Inputs </b> – User information and a click from the user.

<b> Output </b> – The database is updated to remove all the entries related to the unwanted project. I also will 

<b> Criticality </b> – Medium to low criticality. This is just to keep the database cleaned out.

<b> Risks </b> – The code could have the wrong index in an array and remove the wrong project from the list of projects the user has access to.

<b> Dependencies with other Requirements </b> – This requires the ‘Account’ requirement working to be able to access the correct project names, indexes, etc.

# 4. Interface Requirements
## <u> User Interfaces </u>

For the user, the only user interfaces necessary for this system is going to be the web interface, which is available on most devices.

To aid in development, however, the database interface will be necessary for diagnostics of commands sent from the user. The other interface I could require, possibly, are log files to help diagnose any errors or inconsistencies I come across.

## <u> Hardware Interfaces </u>

Hardware interfaces used can be a phone, laptop, or desktop that the user decides to use to access the system.

## <u> Communication Interfaces </u>

The only network interfaces required for use and development will be access to the internet and the MVNU C.S. server’s accessibility to the internet.

## <u> Software Interface</u>

This project will require accessing the MVNU C.S. server, as well as interfacing with the database on the server. I will use Putty for this.

I will also need to use to use WinSCP to help locate and move files from my system to the server.

# 5. Non-Functional Requirements

## <u> Hardware Constraints </u>

This system requires a device with access to a web browser to run, as well as some sort of connection to a network to access the internet / server.

## <u> Performance Requirements </u>

This system requires no memory on a user’s device to operate fully, <i><u> unless the user wishes to save a project summary in the form of a PDF.</u></i> All the information about projects will be saved in the database on the server.

## <u> System Environment Requirements </u>

Some standards that need to be met are the use of HTTPS in the web browser, the program must allow users to make Insert, Update, and Delete requests to the server.

## <u> Security Requirements </u>

The user will need permission to make requests to the database, which will be provided by my username and password. This will be in the PHP code, which is invisible to users.

## <u> Reliability </u>

This system must have as high of a reliability as possible. Preferably, I would like ~99% reliability most of the time.

## <u> Maintenance </u>

The system will be designed in a way that can allow the ability to add more variables to be saved in the database, make use of a log-in system, and will be designed to remove entries in the database that are no longer wanted.

## <u> Portability </u>

This system will be supported on IOS, MacOS, Android, Windows, Linux, and any OS that supports web browser capabilities.

## <u> Extensibility </u>

<i><u>The only systems this program will interact with is the MVNU server, and maybe a system to send an email to users who forget their password. </u></i>

## <u> Development Process Constraints </u>

The only restriction I can come up with is the amount of time I will have over the next several months to work on this project

# <u> 6. System Models </u>

## Sequence Diagrams
![Diagrams-Create_Profile](https://user-images.githubusercontent.com/78101459/203663004-73e5cc32-5953-4ee5-8c27-cbab42913179.jpg)
![Diagrams-Create_Proj](https://user-images.githubusercontent.com/78101459/203663008-525be220-0863-427c-a9b6-9d83cd1afd04.jpg)
![Diagrams-Updating_Proj](https://user-images.githubusercontent.com/78101459/203663007-c834fbf9-a2a0-44f0-9d88-889dee74e25e.jpg)
![Diagrams-Fetching_Proj](https://user-images.githubusercontent.com/78101459/203663002-ec63659c-618e-456f-b41c-3be0432519ec.jpg)
![Diagrams-Print_Report](https://user-images.githubusercontent.com/78101459/203663005-510aa307-74ad-4f6b-af5e-dfb471b80b41.jpg)
![Diagrams-Delete_Proj](https://user-images.githubusercontent.com/78101459/203663006-93889e8b-c50a-4343-9dbe-8a079be41170.jpg)

# <u> 7. Operational Scenarios </u>

## Use-case Diagram
![Diagrams-Use-Case diagram](https://user-images.githubusercontent.com/78101459/203663003-968a3da7-57e3-431e-beec-206bd7840680.jpg)

# <u> 8. Appendices </u>

<b> Putty </b> – Program that allows interaction directly from a developers’ computer with the software of a server. 

<b> WinSCP </b> – Program that allows developers to easily upload files from their system to a server, and vice versa. 

<b> HTTPS </b> – Hyper Text Transport Protocol Secure – is a safer way to make GET and POST requests on the internet. 

<b> OS </b> – Operating System – Software that controls how devices operate. 

<b> IOS </b> – IPhone Operating System – The unique operating system used in iPhones.

<b> MacOS </b> – Mac Operating System – The unique operating system used on Macbooks.

<b> Linux </b> – Operating system that supports the Android operating system. Very reliable and widely used.

<b> PWA </b> - Progressive Web App. These are special Web Applications that are smaller, support push-notifications, and are more easily displayed on mobile devices.



