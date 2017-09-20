## Transfer2go architecture

![Transfer2go architecture](https://github.com/vkuznet/transfer2go/blob/master/static/images/Transfer2goArchitecture.png)

## Transfer2go data/request flow

![Transfer2go data/request flow](https://github.com/vkuznet/transfer2go/blob/master/static/images/Transfer2go_RequestFlow.png)

## Original design diagram

![](http://i66.tinypic.com/25j9kwm.jpg)

Very first destination agent register a transfer request to the main agent. The main agent has the web interface to approve and delete these requests. After approving the request main agent sends an acknowledge message to source agent to push the data to the destination agent. Before sending the acknowledge message to source agent main agent also verifies that weather destination agent is up or not.


## Main-agent with the smart router

![](http://i65.tinypic.com/2yzihzk.png)

Very first the client will register a request to the main agent. It may ask to transfer the entire dataset, partial data set or may be some specific files/blocks. After, getting the request the main agent will fetch the catalog of each registered agent and will filter out the agents which contain the requested data. After filtering out the agents the main agent will fetch the status of each of these agents. This step will provide the details of bandwidth, network latency and load on agents. After that, the main agent will compare this data with the historical data using linear regression with Multiple Variables to select the agent. It will then send an acknowledge message to the destination to pull the data from source agent.
