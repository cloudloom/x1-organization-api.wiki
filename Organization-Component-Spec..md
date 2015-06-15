Goals
Organization component is responsible for capturing, modeling and maintaining a real world Organization. 
Enables segregation of business data by geographies and lines of business. 
The following information is captured
General information like name, company code, website and logo. 
Organization units. 
General information. 
Functions and departments. 
Associated addresses.
Currencies. 
Time zones. 
Contact persons. 
Phone numbers. 
Emails.  
 

Background and strategic fit
One of the elementary functions of any business application is to model the Organization implementing it.  

Creating an organization unit is an integral part of any enterprise application. Organizational data of the entity is maintained and multiple organizations can be maintained and the system allows to capture the detailed information about each organization unit. An organization is one of the primary components and interacts with partners and sales channels.
Assumptions
User will be Anthill Admin users and also Admin users, Anthill admin users are only allowed to create or delete an organization but the admin user of the organization can modify and /or assign sub organizations or map employees( created using business partner ) and positions.
An organizational unit can perform comprehensive independent management accounting .
An organization unit is independent entity unless otherwise a relation created 
AN organization can have multiple organization units - An organization Unit can have multiple departments
A position type, which is static can be linked with departments. A position type will apply only if the same is relevant for the department
Multiple positions can be linked to position types
A partner who is created in the role of an "employee" can only be assigned to a position in the organization unit
Requirements
#
				
 	 	
 
 	 
