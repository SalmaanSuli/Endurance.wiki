Multi-Tier Architecture

Multi-Tier architecture is a [client–server architecture](https://en.wikipedia.org/wiki/Client%E2%80%93server_architecture) in which presentation, application processing and data management functions are physically separated.

The fitness app implements the Multi-tier client-server architectural style which consists of the presentation tier, application tier and the Data tier.
The user will interact with the software using a mobile device or android app by browsing through workouts and diet recommendations, all user inputs will be collected by the presentation tier and process them to the application tier.
On the application tier, the fitness app make use of Firebase real-time database as servers run time and to facilitate the communication to with the database.
Due restricted communication between the user interface and the server via an API, the data tier is separated from the clients for security purpose.