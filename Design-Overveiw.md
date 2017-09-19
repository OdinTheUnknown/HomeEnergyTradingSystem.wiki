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

### Design Notes

![Design Page One](https://scontent-syd2-1.xx.fbcdn.net/v/t34.0-12/21767648_1539970716069411_1542825045_n.jpg?oh=0778330bc4a2dc26579d821157ebb29f&oe=59C0CA0E)
![Design Page Two](https://scontent-syd2-1.xx.fbcdn.net/v/t35.0-12/21764132_1539971176069365_1089594605_o.jpg?oh=098ed0c5f636e909df717275658edaa6&oe=59BFC301)
![Design Page Three](https://scontent-syd2-1.xx.fbcdn.net/v/t35.0-12/21764031_1539971349402681_1689311491_o.jpg?oh=b7545714ab93ac9eb1bac5b89482e927&oe=59C0D716)