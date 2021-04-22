# Sprint 1 Planning

### Participants:
* Garrett Berger: GarrettBWayneState
* Elias Azar: E-Azar
* Fahim Sahel: Fahim-007
* Trevor Trusty: trevortrusty
* Salem Baraka: SalemB-WSU

### Sprint Goal: 
 * Get UI view controllers setup and add users to our database.

### Sprint 1 FRs:
 * FR1: Prompt User with Create Account Message UI
      * FR2: Navigate Button to Authentication Page
 * FR3: Home Page User Form Submit Button
 * FR6: User is Online
 * FR7: Add User Account to the system.
 * FR9: Prompt User with log in to Account Message UI

### Sprint 1 FRs Assigned Roles:
 * Garrett – FR3
 * Elias – FR9
 * Trevor – FR7
 * Fahim – FR1 & FR2
 * Salem - FR6

### Resources:
 * Firebase: https://firebase.google.com/ 


# Breakdown
 * FR1: Prompt User with Create Account Message UI 				(Priority 1)
        * Create view controller (splash screen or dialogue screen)
	       * Add Label with a message saying to create profile or login before proceeding
	       * Add button saying, “Click here” 
	* Add code to the Home page view controller 
	       * Whenever the view on the home view controller is a touch display view controller with all elements on the prompt UI message.

 * FR2: Navigate Button to Authentication Page				(Priority 1)
        * Add code to “Create Account” button view controller
	       * Code should navigate the user to create a profile page

 * FR3: Home Page User Form Submit Button				(Priority 1&2&3)
	* Once a user is set up in firebase and is online
	       * Add code to home VC to hide prompting message view controller 
	* Make the text fields of the keyboard functional for the user
	* Setup tables in authentication on firebase under the user for a user’s parked data 
	* Once the user clicks the “Parked” button
	       * Send the user information to tables set up in firebase to store the data
	* Once the user clicked the “create” button on creating a profile page
	       * Send the user information to tables set up in firebase to store the data

 * FR6: User is Online						(Priority 3)
	* Once a user has successfully log-in
	* Write code saying user is online on (one of the file)?

 * FR7: Add User Account to the system.				(Priority 1)
        * Create authentication user-sign on firebase 
	* Setup table in authentication on firebase for users, then smaller table for a user with their username and user password

 * FR9: Prompt User with Login to Account Message UI			(Priority 2)
        * Create view controller
	      * Add Label with a message saying to login to an account
	      * Add button saying, “login” 
	* Add code to the Home page view controller 
	      * User has created an account now needs to log in 
	* Whenever the view on the home view controller is touched
