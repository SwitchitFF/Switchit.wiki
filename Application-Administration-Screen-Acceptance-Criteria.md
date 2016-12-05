```gherkin
Feature: Application Administration Screen
	Application Administration will allow an authorized user to manage details about a Switchit-managed application. These details include:
	1. The name of the application
	2. A list of Switchit application administrators
	3. An optional description of the application
	4. A list of flags that belong to the application	

Scenario: Application Admin screen is opened for Add
        Given the application Admin Screen is opened with no ApplicationId
        A blank field for name of the application is displayed
	And a blank field for the application description
	And a Save button is displayed 
        And the Save button is enabled		        	   

Scenario: Application Admin screen is opened for Edit
        Given the application Admin Screen is opened with an existing ApplicationId
	Then the name of the application is displayed in an editable text field
	And the application description is displayed in an editable text field
        And the list of administrators is displayed 
        And a list of switches is displayed

Scenario: The Administrators List is Displayed
        Given the Administrators list has more than 1 member 
        Then'Add' button enabled
        And the 'Remove' button is enabled

Scenario: The Administrators List is Displayed
        Given the Administrators list has 1 member 
        Then'Add' button enabled
        And the 'Remove' button is not displayed

Scenario: The Switches List is Displayed
        Given the Switches list has 0 members
        Then'Add' button enabled
        And the 'Remove' button is not displayed

Scenario: The Switches List is Displayed
        Given the Administrators list has at least 1 member 
        Then'Add' button enabled
        And the 'Remove' button is enabled

Scenario: Application is updated in Edit Mode

And the user has clicked the Save button		
	Then the application is added to the data store 
	And the application name is set to the name in the application name field
	And the description set to the text in the application description field
	And the user adding the application is added to the data store as an administrator of the application	
	And the screen is refreshed to display the user in the list of administrators with an 'Add' button enabled and 'Remove' button not displayed
        And a blank list of switches is displayed with an 'Add' button enabled and 'Remove' button not displayed
        And the 'Clear' button is 

Scenario: Successful addition of a new application to Switchit with an application description
	Given A user has elected to add a new application to Switchit
	And the application name does not already exist in Switchit
        And a list of switches is not displayed
	When the user has filled in the name of the application
	And the user has filled in the application description
	And the user has clicked the Save button		
	Then the application is added to the data store 
	And the application name is set to the name in the application name field
	And the description set to the text in the application description field
	And the user adding the application is added to the data store as an administrator of the application	
	And the screen is refreshed to display the user in the list of administrators with an 'Add' button enabled and 'Remove' button not displayed
        And a blank list of switches is displayed with an 'Add' button enabled and 'Remove' button not displayed
        And the 'Clear' button is 

Scenario: The 'Clear' button has been clicked before the application has been saved
        Given that the user has filled in some or all of the application information
        And the application has not been saved by clicking the 'Save' button
        Then a confirmation message is displayed

Scenario: A confirmation Message is acknowledged
        Given The user has clicked the message acknowledgement button on a messagebox 
        And the message was triggered by a 'Clear' button
        Then All text boxes are cleared of information
        And the messagebox is closed.

Scenario: A confirmation Message is denied
        Given The user has clicked the message Cancel button on a messagebox 
        And the message was triggered by a 'Clear' button
        Then the messagebox is closed.

Scenario: The 'Clear' button has been clicked after the application has been saved
        Given that the application has been saved by clicking the save button
        And the Clear button has been clicked
        Then no action is taken

Scenario: The administrator user is the only administrator in the list
       
Scenario: There is >1 administrator user in the list

Scenario: There are 0 switches in the list

Scenario: There is >1 switch in the list


Scenario: Successful add of a new application to Switchit without an application description
	Given A user has elected to add a new application to Switchit
	And the application name does not already exist in Switchit
	When the user has filled in the name of the application
	And the user has clicked the Save button		
	Then the application is added to the data store 
	And the application name is set to the name in the application name field
	And the description set to null
	And the user adding the application is added to the data store as an administrator of the application	
	And the screen is refreshed to display the user in the list of administrators with an 'Add' button enabled and 'Remove' button not displayed
        And a blank list of switches is displayed with an 'Add' button enabled and 'Remove' button not displayed
		
		
Scenario: Failed add of a new application to Switchit Due to Already Existing Application Name
	Given A user has elected to add a new application to Switchit
	And the application name already exists in Switchit
	Then the user is shown an error message "The application '<application name>' already exists."

Scenario: Failed add of a new application to Switchit Due to a Missing Application Name
	Given A user has elected to add a new application to Switchit
	And the user has clicked the Save button		
	But the Application Name field is empty
	Then the user is shown an error message "An application cannot be added to Switchit without an application name."
	And the focus should return to the Application Name field
	
Scenario: Failed add of a new application to Switchit Due to Connectivity Issue
	Given A user has elected to add a new application to Switchit
	And the application cannot connect to the backing data store 
	Then the user is shown an error message "Switchit could not talk to the database. The application '<application name>' was not saved."
	


'''