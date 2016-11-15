```gherkin
Feature: Application Administration Screen
	Application Administration will allow an authorized user to manage details about a Switchit-managed application. These details include:
	1. The name of the application
	2. A list of Swtichit application administrators
	3. An optional description of the application
	4. A list of flags that belong to the application	

Scenario: Application screen is opened
	
Scenario: Successful add of a new application to Switchit with an application description
	Given A user has elected to add a new application to Switchit
	And the application name does not already exist in Switchit
	When the user has filled in the name of the application
	And the user has filled in the application description
	And the user has clicked the Save button		
	Then the application is added to the data store 
	And the application name is set to the name in the application name field
	And the description set to the text in the application description field
	And the user adding the application is added to the data store as an administrator of the application	
	And the screen is refreshed to display the user in the list of administrators
	
Scenario: Successful add of a new application to Switchit without an application description
	Given A user has elected to add a new application to Switchit
	And the application name does not already exist in Switchit
	When the user has filled in the name of the application
	And the user has clicked the Save button		
	Then the application is added to the data store 
	And the application name is set to the name in the application name fieldescription
	And the description set to null
	And the user adding the application is added to the data store as an administrator of the application	
	And the screen is refreshed to display the user in the list of administrators	
		
Scenario: Failed add of a new application to Switchit Due to Already Existing Application
	Given A user has elected to add a new application to Switchit
	And the application name already exists in Switchit
	Then the user is shown an error message "The application '<application name>' already exists."

Scenario: Failed add of a new application to Switchit Due to a Missing Application Name
	Given A user has elected to add a new application to Switchit
	And the user has clicked the Save button		
	But the Application Name filed is empty
	Then the user is shown an error message "An application cannot be added to Switchit without an application name."
	And the focus should return to the Application Name field
	
Scenario: Failed add of a new application to Switchit Due to Connectivity Issue
	Given A user has elected to add a new application to Switchit
	And the application cannot connect to the backing data store 
	Then the user is shown an error message "Switchit cold not talk to the database. The application '<application name>' was not saved."
	


'''