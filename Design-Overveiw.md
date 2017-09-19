# design
The basic design of the system uses 4 agents: a "Home" agent and 3 "Retailer" agents with a Sniffer agent to display sent messages. this can be extended for the Home and Retailer to enter negotiations for the best price and by giving agents appliances, which would communicate with home agents and determine the energy it requires.
## Agents
### Home Agent
* Buys electricity from the retailers, 
* Has a GUI for user interface,
* Ticker behavior to wait a reasonable amount of time between finding better prices,
* Sends messages to retailer to receive price.
### Retailer Agent
* Two state system:
*     Idle: waits for messages from external agents, does not handle any functionality (saving system resources),
*     Negotiating: Responds to any and all messages it has received, calculates costs and negotiates trades. Returns to idle state when no more messages.
### Appliance Agents (OPTIONAL)
* Holds a double kilowatt_hours,
* Negative means produce.

### Design Notes

![Design Page One](https://scontent-syd2-1.xx.fbcdn.net/v/t34.0-12/21767648_1539970716069411_1542825045_n.jpg?oh=0778330bc4a2dc26579d821157ebb29f&oe=59C0CA0E)

![Design Page Two](https://scontent.fcbr1-1.fna.fbcdn.net/v/t35.0-12/21764132_1539971176069365_1089594605_o.jpg?oh=260c4936eb7f97357e5f98c45de81487&oe=59C26601)

![Design Page Three](https://scontent.fcbr1-1.fna.fbcdn.net/v/t35.0-12/21764031_1539971349402681_1689311491_o.jpg?oh=52877f2adaca164f6dfeb7d39fabf7db&oe=59C2D156)