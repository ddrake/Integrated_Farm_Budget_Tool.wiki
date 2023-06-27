# Welcome to the Integrated Farm Budget Tool (IFBT) Wiki!
## About IFBT
The Integrated Farm Budget Tool is designed to help conventional grain (corn, soybeans, wheat) farmers make optimal selections for _Title_ (government program), _Crop Insurance_ and _Grain Marketing_.  It tracks relevant harvest futures prices and calculates estimates for crop insurance premiums and indemnities as well as title payment under arbitrary price/yield scenarios.

## Getting Started
* The best time to start budgeting a crop year is in January or early February so you can start to make decisions on crop insurance and title in February and March and begin to contract price and basis for a portion of your expected crop. Note that crop insurance premiums computed before the end of the projected price discovery (late February for corn and soybeans in many counties) are rough estimates based on the previous year’s price volatility and the current harvest futures price.  These estimates are updated as the final values become known.
* Point your browser at [ifbt.farm](https://ifbt.farm)
* Register for free (Your email address will never be shared by us).
* Once logged in, you will be directed to your dashboard, where you can add a farm for the current crop year.  To add a farm, simply specify a farm name, your state and primary county (the county where most of your farming is done).
* If your farm land lies in disconnected regions, you may create more than one farm.  You can have up to ten farms for a given crop year, but note that no aggregation is currently performed across different farms.
* If your state or county is [not supported](Unsupported-states-and-counties), please let us know by by creating an [Issue](https://github.com/ddrake/Integrated_Farm_Budget_Tool/issues) which describes your grain farm operation.  We currently support most counties in 33 states.
* Adding a farm automatically adds the set of _Farm crops_ which can be insured by the USDA Risk Management Agency (RMA).  If any of these crops is not included in your crop plan, simply leave its planted acres set to zero and don't add a "budget" for it.
* For each crop you do intend to plant, you will want to edit it to match your situation as accurately as possible.  It's especially important to specify whether or not a crop is (primarily) irrigated, since that choice determines the available set of budgets.  For some items, such as trend-adjusted APH yield, corn base acres, or PLC yield, you may need to consult your crop insurance agent or FSA office for precise values.
* You will also want to add a "budget" for each of your farm crops, by selecting one from the list that best matches your yield and land rent cost.  This will bring in a number of cost items to help you get started quickly.  All budget items can be edited as desired, but with the understanding that cost items correlate strongly with yield, so that changes to the expected yield may necessitate changes to cost items to maintain the overall accuracy of the budget.  For more information, see the [Farm Crop Budgets](Farm-Crop-Budgets) page.
* You can edit your corresponding _Market crops_ to reflect any marketed grain or locked basis
* You can edit your corresponding _FSA crops_ with your PLC yield and initial allocation of base acres to PLC or ARC-CO.
* Once your crops are set up to your satisfaction, you can view a detailed budget and a set of sensitivity tables for your farm.
* The sensitivity tables show the effect of changes to price and yield on the farm's revenue, cost, title, crop insurance indemnity and overall farm profit assuming that changes to price and yield affect all crops proportionally.
* You can also apply individual yield and price sensitivity parameters to each crop and view the results in the detailed budget.
* Soon you will be able to save a baseline budget and later view its variance with respect to a modified "actual" budget.
* Using the budget and sensitivity tables, you can test the effect of different crop insurance and title selections and choose selections in your risk comfort zone.
* Once the spring planting is complete, you may wish to update your budget based on your current yield estimates.  This can be done very simply by adjusting the yield factor for each crop.  Adjusting the yield factor up (down) generates an increase (decrease) to a fixed percentage of your non-land costs.
* When the crop year is complete, and if you know the actual revenue and costs for the crop year, you can adjust any and all budget items to reflect the actual outcome and view variances against the baseline budget.
## Getting Help
* If you encounter an issue with this application, please feel free to post an [Issue](https://github.com/ddrake/Integrated_Farm_Budget_Tool/issues) with any information that you think might help us to resolve it.  You can also create an issue if you notice a feature that could be useful is missing from this tool.
* For general questions on using the tool, try posting to the [Discussions](https://github.com/ddrake/Integrated_Farm_Budget_Tool/discussions) forum, or if you're already an expert, consider contributing to the project by answering questions asked by newcomers.



