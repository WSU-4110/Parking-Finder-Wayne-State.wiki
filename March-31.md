# Sprint 3 Planning

### Participants:
* Garrett Berger: GarrettBWayneState
* Elias Azar: E-Azar
* Fahim Sahel: Fahim-007
* Trevor Trusty: trevortrusty
* Salem Baraka: SalemB-WSU

### Sprint Goal: 
 * Finish the project by making sure the map has all the functionality necessary for the users to use.
   * Buttons added 
   * Concepts added from sprint 2 retrospective

### Assignment #5 Roles:
 * Garrett – FR7
 * Salem – FR6
 * Section 3 – Trevor
 * Trevor – FR5
 * Fahim - 

### Sprint 3 FRs:
 * FR8 - User Account Remember Me
 * FR10 - User “Forgot Password” Link
 * FR11 - Prompt User with Available Parking Location UI
 * FR14 - Notify Users Parking Spot Time is Extended
 * FR16 - Notify Users Parking Zone is Full
 * FR18 - Notify Users Parking Zone is Available

### Sprint 3 FRs Assigned Roles:
 * Garrett – FR11 & help with, FR14/FR16/FR18
 * Elias – FR8
 * Trevor – FR10
 * Fahim – FR14/FR16/FR18
 * Salem - FR14/FR16/FR18

### Waiting:
 * Update GitHub page
     * fix issue behind/ahead main
     * update wiki

# Breakdown
 * FR8: User Account Remember Me			(Priority 2 or 3)
     * Similar to FR6, however, currently not functioning properly
     * Revised google doc link garrett created

 * FR10: User “Forgot Password” Link			(Priority 1 or 2)	
     * Revised google doc link garrett created

 * FR11: Prompt User with Available Parking Location UI		(Priority 3)
     * Write from storage or database to app telling users that this specific zone has a user with the following extended, full, empty 
     feature buttons currently pressed (using).
        * Default be grey
        * Pin will be red
        * Happens if only one user clicks the full button
        * Pin will be green
        * Happens if only one user clicks the available button at that zone
        * Pin will be blue
        * Happens if only one user clicks the extended button

 * FR14: Notify Users Parking Spot Time is Extended			(Priority 1)
     * Create firebase table with all zones (storage maybe database)
     * If the user pressed the extended button, then fill them (user-id) for that particular zone.

 * FR16: Notify Users Parking Zone is Full			(Priority 1)
     * Create firebase table with all zones (storage maybe database)
     * If the user pressed the full button, then fill them (user-id) for that particular zone or just make yes or return 1 that its full.

 * FR18: Notify Users Parking Zone is Available			(Priority 1)
     * Create firebase table with all zones (storage maybe database)
     * If the user pressed the empty (available) button, then fill them (user-id) for that particular zone.
