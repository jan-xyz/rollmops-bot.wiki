The architecture is aiming to follow the Single Responsibility Principle (SRP; https://en.wikipedia.org/wiki/Single_responsibility_principle) as well as the Adapter Pattern (https://en.wikipedia.org/wiki/Adapter_pattern).

The architecture described on this page is a rough outline of how it is supposed to look. While we work on the project we will continuously refactor to make sure that we are conform with the SRP.

                                  |CursesUiImpl|      |InMemoryDataHandlerImpl|
                                              |        |
                                              |        |
                                   |UIInterface|      |DataHandlerInterface|
                                              |        |
                                              |        |
                                             |----------|
    |SlackImpl| <--> |ProtocolInterface| --> | Rollmops | <--> |CapabilitiesInterface| <--> |ImageSearchImpl|
                                             |----------|
                                                  |
                                                  |
                                        |ConversationInterface|
                                                  |
                                                  |
                                          |ConversationImpl|

# Interfaces
These interfaces are used to ensure that the boundaries are kept clean. 
## Protocol Interface
The protocol interface is aiming to abstract the connection to any service (e.g. Slack, Telegram). Any class that aims to connect to such a service needs to behave like this interface.
## Conversation Interface
The class that is used to react on the message that is received from the protocol. It analyses the message and comes back with a specific action (e.g. `search` or `jenkins`) and the parameters for that action (e.g. `yellow flower` or `jenkins_job_title`).
## Capabilities Interface
Any class that is used to give the bot a new capability should behave like this interface. That includes image searches, web searches, conversational capabilities and what ever else. This is probably the most vague interface at the moment and will hopefully evolve into something more concrete. NLP can be seen as a capability on its own and triggers other capabilities if they exist or respond accordingly.
## UI Interface
Any class that wants to monitor the communication and activity of the bot should behave like this interface. That can be anything from storing it in a log file to displaying data dynamically on screen.
## Datahandler Interface
Any class that is used to store data should implement this interface. It can be a simple in memory representation of the conversation including user status, or write to a database to store it persistently.

# Miscellaneous
This section should be extended once there are concrete other interfaces or classes that join the team.