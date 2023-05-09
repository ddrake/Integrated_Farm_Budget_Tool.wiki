Welcome to the Integrated Farm Budget Tool (IFBT) wiki!

For now, this wiki is geared toward collaborators, with thoughts on how the application might evolve.  Before the application goes into production, some pages should be added to help users.  Everything here is subject to change if a better idea comes along.

# Proposed Application Flow

* A new user visiting the site sees a page with some tasteful graphics, explanatory text and a button "Click to sign up for free".  It might be nice to let a non-logged in visitor play with a sample farm and budget, perhaps allowing changes only to sensitivity parameters, but letting the visitor see what a budget looks like, what a sensitivity table looks like, etc...
* When a user clicks to sign up, they enter a username, password and email address, and are automatically logged in.
* A user logging in for the first time sees a dashboard page with a button "Add a Farm Year".  A returning user may also see links to view or edit information for existing Farm Years.  Clicking "Add a Farm Year" opens a form with required fields:
   * Farm name
   * Crop year (default to current year)
   * State (one of 33 [supported states](https://github.com/ddrake/Integrated_Farm_Budget_Tool/wiki/Unsupported-states-and-counties))
   * Primary county (one of 2517 [supported counties](https://github.com/ddrake/Integrated_Farm_Budget_Tool/wiki/Unsupported-states-and-counties))
   * Cropland acres owned
   * Cropland acres rented
   * ... a few other fields
* When this form is submitted with valid data two things happen automatically.
   * the application adds a set of *Farm Crops* (e.g. Corn, FS Beans, Winter Wheat, Spring Wheat, DC Beans -- each of which may be irrigated or non-irrigated) to the Farm Year based on the crops, crop types and practices supported both by our application and by the RMA for crop insurance.  Each of these has a set of fields with default values for the user to update.
   * the application adds a set of *Market Crops* (i.e. Corn, Beans, Winter Wheat, Spring Wheat) for which a market price can be identified.
   * the application adds a set of *FSA Crops* (e.g. Corn, Beans, Wheat) to the Farm Year corresponding to the Farm Crops.  Each of these has a set of fields with default values for the user to update.  Each farm crop references a market crop, and each market crop references an FSA crop.
* The user is asked to update the Farm Crop, Market Crop and FSA Crop fields to match their operation, critically specifying for each Farm Crop whether it is primarily *irrigated* or primarily *non-irrigated*.
* For now, users are not allowed to delete any of the pre-assigned Farm Crops, though they can 'deactivate' a Farm Crop by setting its "planted acres" to zero.  This has the advantage of letting a user try different crop acre allocations and see the effect on cash flow and net income.
* Crop insurance premiums for all options (Farm, County, SCO and ECO) are calculated and saved for each farm crop when all required information has been entered.
* Once a user has set the irrigated status for each crop, they are prompted to click "Add Budget Information"
* Doing so causes the application to create a custom Budget with one or two *Budget Crop* columns pulled from one or more pre-defined system budgets, one or two *Budget Crops* corresponding to each Farm Crop. Two Budget Crops map to a single farm crop if they are rotated/non-rotated scenarios of a crop, for example, budget crops "Corn on Corn" and "Corn on Beans" both map to the Farm Crop "Corn".  Each Budget Crop consists mainly of expense item fields.  The application makes this selection to match the user's county and Farm Crops as closely as possible.
* The user is free to edit any budget item as desired.  There may also be a procedure for a user to be able to replace one or more Budget Crop columns from other Budgets, but that feature may have to wait until after we have a production version running.
* If a user later changes the irrigated status of a Farm Crop, the application asks whether they want to replace the corresponding Budget Crop column(s).  If they accept, the application selects one or more Budget Crop columns and performs the replacement.
* At some point in the crop year, perhaps early April, once decisions on crop insurance and government program have been made, a user may wish to create a *Baseline* budget.  This is essentially a snapshot of all the data associated with the Farm Year including the commodity prices at that moment.  A user can have only one Baseline budget for a Farm Year, but can replace a Baseline budget with a new one (normally not recommended).  The Baseline budget allows a user to view a Budget Variance report, which is similar in format to a Budget report, but shows changes between Baseline and current.  
* At any time, a user may print or export their current budget or Baseline budget to PDF or spreadsheet (depending on what we can implement easily).
* Once the data is in place for a crop year, a user can view sensitivity tables centered on the current price/yield information.
* A user can create any number of Farm Years, based on different crop years and/or different farms.  These are totally independent of each other, except that some data from a previous Farm Year may be used to set defaults for a subsequent Farm Year.



