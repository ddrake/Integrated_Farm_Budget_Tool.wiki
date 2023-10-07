## Integrated Farm Budget Tool (IFBT) User Guide
### About IFBT
![](https://ifbt.farm/static/main/images/wiki/corn.png)

The Integrated Farm Budget Tool is designed to help conventional grain (corn, soybeans, wheat) farmers make optimal selections for _Title_ (government program), _Crop Insurance_ and _Grain Marketing_ by minimizing risk while maximizing projected cash flow.  It tracks relevant harvest futures prices and computes estimates for crop insurance premiums and indemnities as well as title payment under arbitrary price/yield scenarios.

### Getting Started
#### Register
The best time to start budgeting a crop year is in January or early February so you can start to make decisions on crop insurance and title in February and March and begin to contract price and basis for a portion of your expected crop. Note that crop insurance premiums computed before the end of the projected price discovery (late February for corn and soybeans in many counties) are rough estimates based on the previous year’s price volatility and the current harvest futures price.  These estimates are updated as the final values become known.

Point your browser at [ifbt.farm](https://ifbt.farm)

Register for free (Your email address will never be shared by us).

![](https://ifbt.farm/static/main/images/wiki/register.png?id=1)

You should see a message like this:

![](https://ifbt.farm/static/main/images/wiki/activate.png?id=1)

Check your inbox (and spam) folder for an email verification link.  Click that link and you'll be automatically logged in.

![](https://ifbt.farm/static/main/images/wiki/confirm_email.png?id=1)

Once logged in, you will be directed to your farm years page and prompted to add a farm for the current crop year.

![](https://ifbt.farm/static/main/images/wiki/no_farms.png?id=1)

If at any time, you decide that this tool is not for you, you can simply *delete all your farm years*, and then click the "Delete Account" link in the top right of the page.  Once that is done, none of your information will remain in our system.  For more on this, see our [Privacy Policy](https://ifbt.farm/privacy/).

#### Add a farm year
To add a farm for the current crop year, simply specify a farm name, your state, and your _primary_ county (the county where most of your farming is done).

![](https://ifbt.farm/static/main/images/wiki/create_farm_year.png?id=1)

If your farm land lies in remotely disconnected regions, you may wish to create more than one farm.  You can have up to ten farms for a given crop year, but note that no aggregation is currently performed across different farms.

If your state or county is [not supported](Unsupported-states-and-counties), it's likely that your county has no RMA-insurable commodity grain crops (i.e. corn, wheat, soybeans). If that is not the case, please let us know by by creating an [Issue](https://github.com/ddrake/Integrated_Farm_Budget_Tool/issues) which describes your grain farm operation.  We currently support most counties in 33 states.

Adding a farm automatically adds the set of _Farm crops_ which can be insured by the USDA Risk Management Agency (RMA).  For each of these, an associated _Market crop_, which has a futures price, is created.  For each Market Crop, an associated FSA Crop, one of Corn, Beans or Wheat, is created.

After creating your farm you'll be returned to your Farm Years page.

![](https://ifbt.farm/static/main/images/wiki/farm_years.png?id=1)

Next, click on the Dashboard link for your new farm.  The Dashboard provides easy access to all your input data and outputs.  We'll need to input some data before the outputs will be useful.

![](https://ifbt.farm/static/main/images/wiki/dashboard.png?id=1)

#### View and Update your Farm Year Details

If you click on your Farm Year Details, you may notice that there are quite a few zero values on the detail view.

![](https://ifbt.farm/static/main/images/wiki/farm_year_details.png?id=1)

Click the Edit button at the bottom of the page to update specific information about your farm, which will be included in your budget.

#### Update your farm crops
The top part of the Crop Acreage / Crop Insurance form lets you enter key information about the crops you intend to plant, including some values we need to estimate Crop Insurance premiums.  You may need to ask your crop insurance agent to provide you with some of these values. Once you've made your acreage allocation decisions, these fields will not likely need to change.  It's especially important to specify whether or not a crop is (primarily) irrigated, since that choice determines the available set of "budgets" to be discussed in the next section.  If there are automatically-added crops which you don't want to included in your crop plan, simply leave their planted acres set to zero.

![](https://ifbt.farm/static/main/images/wiki/farmcrops_update1.png?id=1)

The bottom part of this form lets you update your crop insurance choices.  After viewing "sensitivity tables", to be discussed below, you may wish to change some of these settings and compare outcomes under a range of possible yields and harvest prices.

![](https://ifbt.farm/static/main/images/wiki/farmcrops_update2.png?id=1)

#### Add budgets
You will want to add a "budget" for any crop for which you have title acreage (PLC or ARC-CO). Try to select one from the list that best matches yield and land rent (as well as your region, if budgets are available for it).  This will bring in a number of cost items to help you get started quickly.  All budget items can be edited as desired, but with the understanding that cost items correlate strongly with yield, so that changes to the expected yield may necessitate changes to cost items to maintain the overall accuracy of the budget.  For more information, see the [Farm Crop Budgets](Farm-Crop-Budgets) page.

The "yield variability" value is the percentage of your total non-land cost which varies with yield.  For example, replacement fertilizer is proportional to yield.  The value included with the budget can be edited, but this should be done only after analyzing each cost item for its variability and contribution to non-land cost.

#### Update Market crops
You should edit your corresponding _Market crops_ and _Contracts_ to reflect any contracted futures or basis and provide a default basis for un-marketed grain.

#### Update FSA crops with information neeed to compute government title payments.
You should edit your corresponding _FSA crops_ with your PLC yield and initial allocation of base acres to PLC or ARC-CO.

#### Viewing Outputs
Once your crops are set up to your satisfaction, you can view a detailed budget and a set of sensitivity tables for your farm.

The sensitivity tables show the effect of changes to price and yield on the farm's revenue, cost, title, crop insurance indemnity and overall farm profit assuming that changes to price and yield affect all crops proportionally.

You can also apply individual yield and price sensitivity parameters to each crop and view the results in the detailed budget.

#### Decision Phase
Using the budget and sensitivity tables, you can test the effect of different crop insurance and title selections on cash flow and choose selections that provide the best trade off between low costs and low risk to your bottom line.

#### Post-Decision Phase
Once the spring planting is complete, you may wish to update your budget based on your current yield estimates.  This can be done very simply by adjusting the yield factor for each crop.  Adjusting the yield factor up (down) generates an increase (decrease) to a fixed percentage of your non-land costs.

Updating your contracted prices and basis as the crop year proceeds will improve revenue estimates.

When the crop year is complete, and if you know the actual revenue and costs for the crop year, you can adjust budget items to reflect the actual outcome and view variances against the baseline budget.

### More Information / Getting Help
You may wish to watch some or all of the [tutorial videos](https://www.youtube.com/playlist?list=PLtK9WRr4peUo7E8guq2992McdADixAh1U), which cover in more detail strategies for using this tool to make the best possible decisions for your farm.

If you ever encounter a 500 response code (Application Error), you can be sure that we've already been notified of the issue, and that it will be solved as soon as possible.  We'll notify you by email when it has been fixed.  If you think you've found a computation error (i.e. incorrect value reported) with this application, please feel free to post an [Issue](https://github.com/ddrake/Integrated_Farm_Budget_Tool/issues) with any information that you think might help us to resolve it.  You can also create an issue here if you notice a feature that could be useful is missing from this tool.

For general questions on using the tool, try posting to the [Discussions](https://github.com/ddrake/Integrated_Farm_Budget_Tool/discussions) forum, or if you're already an expert, consider contributing to the project by answering questions asked by newcomers.