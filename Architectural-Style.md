Multi-Tier Architecture

https://media-protected.taiga.io/attachments/9/4/6/2/505180d3d7693f612d66fad770127ec1d2ec5ec734e3eed802079c322993/en_green.png?token=Y3NJEg%3AFQ-foOELaKzJux3hcr2EzZxuv26vQtOGwI3gx5E3nvR0owgQsVty_LxN88OvBFCBmVKSMHWytp3JuiNg0QQdJw#_taiga-refresh=wikipage:1651085

Multi-Tier architecture is a [client–server architecture](https://en.wikipedia.org/wiki/Client%E2%80%93server_architecture) in which presentation, application processing and data management functions are physically separated.

The fitness app implements the Multi-tier client-server architectural style which consists of the presentation tier, application tier and the Data tier.
The user will interact with the software using a mobile device or android app by browsing through workouts and diet recommendations, all user inputs will be collected by the presentation tier and process them to the application tier.
On the application tier, the fitness app make use of Firebase real-time database as servers run time and to facilitate the communication to with the database.
Due restricted communication between the user interface and the server via an API, the data tier is separated from the clients for security purpose.