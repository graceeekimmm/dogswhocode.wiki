Entry Interview: <http://youtu.be/TU3Op3IDYGk>
![Lofi Mockup 1](http://i.imgur.com/x4atiqJ.jpg)
![Lofi Mockup 2](http://i.imgur.com/m0vLn2s.jpg)


CUCUMBER USER STORIES
Feature: generate a reminder given medical information
	
	As a concerned dog caretaker 
	So that I can give dogs the right treatment at the right time
	I want to see a reminder telling me what treatment is needed

Background:

 	Given the following dogs exist:
 	| name      | age | breed         | vaccination_date | ... |
 	| Bryan     | 4   | dog_type_1    | 26-Mar-2015      | ... |
 	| Kevin     | 2   | dog_type_2    | null             | ... |
  	| Sanchez   | 7   | dog_type_3    | 5-Mar-2015       | ... |
 	| Munar     | 10  | dog_type_4    | 12-July-2016     | ... |
  	Given I am on the Family Dog Rescue home page

Scenario: change vaccination date to an earlier date
	
        Given that today is "February 24, 2015"
        Given I select "Bryan" within the dog list
        And I press "edit info"
	Given I update "vaccination date" to February 26, 2015
	And I press "save"
	When I am on the Family Dog Rescue home page
	Then I should see a reminder to vaccinate "Bryan" in 2 days
	Then I should not see a reminder to vaccinate "Munar" in 504 days

Scenario: select dog in reminder box
	
        Given that today is February 24, 2015
	When I press "Sanchez" within the reminder
	Then I should see all medical information of "Sanchez"