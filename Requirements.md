## Functional requirements
* The system will allow to an user to login to the application.
* The system will allow to an user could logout from the application.
* The system will allow to accept by employer a new user who did a registration.
* The system will allow to change a permission to an user.
* The system will allow to take/delete a sick day or vacation.
* The system will allow to accept/rejected employee's sick day or vacation by employer.
* The system will allow to set a default value for a sick day for all employees.
* The system will allow to set a default value for a sick day for a specific employee.
* The system will allow to add an employee's overtime to a vacation hours.
* The system will allow to notify employees that their vacation is going to expire soon. 
* The system will allow to set a date for the notification.
* The system will allow to keep the history of default values for sick day.
* The system will allow to change a localization (CZ, EN)
* The system will allow to import a file of employee's vacation from a xls file.
* The system will allow to export employee's vacation to a pdf file 

## Non-functional requirements

* The application will contains test of:
  * unit tests
  * functional tests

* The application will be deployed by automation tools.

## Technical requirements

* The web application will use Angular framework.
* The server application will use Java Spring framework.
* The login to application will be via Google OAuth.
* The data will be stored at MariaDB database system.
* For the software versioning will be used the git.
* The source codes will be stored at Github.com
* The application will be wrapped by a docker container.