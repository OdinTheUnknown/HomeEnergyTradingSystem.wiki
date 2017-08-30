# design
the basic design of the system uses 4 agents, a home agent and 3 retailer agents with a sniffer agent too show messages. this can be extended for the home and retailer too enter negotiatins for the best price and by giving agents too appliances.
## Agents
### Home Agent
* buys electricity from the retailers. 
* has a GUI for user interface
* ticker behaviour too wait a resniable amount of time between finding better prices
* sends messages too retailer too receive price
### Retailer Agent
* two state system:
*     waits for a request from the Home Agent
*     responds with pricing
*     waits for reply
### Appliance Agents (OPTIONAL)
* holds a double kilowatt_hours
* negative means produce