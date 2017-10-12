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
  * Idle: waits for messages from external agents, does not handle any functionality (saving system resources),
  * Negotiating: Responds to any and all messages it has received, calculates costs and negotiates trades. Returns to idle state when no more messages.
### Appliance Agents (OPTIONAL)
* Holds a double kilowatt_hours,
* Negative means produce.

### Design Notes

![Design Page One](https://i.imgur.com/hXYPXdY.png)

![Design Page Two](https://i.imgur.com/BQ0hLed.png)

![Design Page Three](https://i.imgur.com/JUX3aPb.png)