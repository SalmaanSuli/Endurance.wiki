Logical View



The logical view is concerned with the functionality that the system provides to end-users. We will use state diagram to represent this view model.



The user will be required to start the app.
The user will be required to register to access the app.
When the user register the details will be delivered to the database.
Then the user can log in from there.
If the details entered are not valid the user will be required to login again,
Else if the details are valid, the user will be logged in and taken to homepage.
From the homepage you can either logout,
or go to task screen where you can choose to navigate to another page,
or go to rules screen like wise,
or view workouts or diet recommendations.


![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.52-AM2.jpeg)

![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.52-AM1.jpeg)

-----------------------------------------------------------------------------------------------------------------------------------------------------------




Process View



The process view deals with the dynamic aspects of the system, explains the system processes and how they communicate, and focuses on the run time behavior of the system. For Process view we will be using activity diagrams.



At runtime, the page for registering or logging is displayed. If the user chooses to register; username, email and password are requested, then are entered, then added to the database of users to be authenticated for future reference. However, if the username or email are already taken, the page prompts entry of a new email/username that is not taken. The user is registered to the system, then subsequently automatically logged in and taken to the landing page (i.e. the log view).
When logging in subsequently, the user’s email and password are filled in, then validated. If the wrong email or password is entered, the user is prompted to re-enter valid details. When valid details are submitted and authenticated, the user is switched to the landing page.





From home page a user can choose add, update or delete rules and tasks as they wish with the details and description of that particular rule or goal.
User can go to workout where they can choose the fitness goal and view workout suitable for the goal. The workouts of the picture of the target part , name of the workout as well as instructions on  how to perform the workout.


![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.50-AM.jpeg)

![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.50-AM1.jpeg)


///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

Development View



The development view illustrates a system from a programmer's perspective and is concerned with software management. Fro development view we will be using Component diagram.



The registration UI submits user registration through auth0 to the database. The database stores information and send feedback to the user and give them access to the log page
The login UI through auth0 verifies the user credentials in the database. After successful verification, the user is given access to the app home page.

![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.51-AM.jpeg)



Physical View



The physical view (aka the _deployment view_) depicts the system from a system engineer's point of view. It is concerned with the topology of software components on the physical layer as well as the physical connections between these components. For Physical view we will be using deployment diagram.



The project is made up of 3 components: The user client, Application server and DB server.
The client is the app that the user uses and through use it requires data from the database in order to perform certain functions.
The application server is comprised of three main pages ( Login page, Register page and Homepage), which is more like the functionality of the app.
The DB server stores all the project’s data. It receives Firebase statements from the application server, executes them and returns them to the client to continue with its functions.


![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.51-AM1.jpeg)

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////






Scenarios



The description of an architecture is illustrated using a small set of use cases or scenarios, which become a fifth view. The scenarios describe sequences of interactions between objects and between processes. They are used to identify architectural elements and to illustrate and validate the architecture design. We will be using use case diagram for this view model.



The user is able to create an account (register).
The user is able to login to an existing account.
Users can create profiles
When users start the app they will see welcome animation
User can add tasks( plans they wish to follow), in this case daily tasks
Users can tick off the Completed tasks, so they don't skip or repeat tasks.
User can update/delete goals or tasks
User can list goals specifically by time frames (daily, weekly, monthly and yearly)
User can update or delete rules
User can logout from the app
When the user go to workout page, they can choose the fitness plan and view the workouts suitable for them.
The user can view the diet recommendation which has the instruction about the particular meal type.



![](https://shreddedgeeks.one/wp-content/uploads/2022/11/WhatsApp-Image-2022-11-15-at-9.57.52-AM.jpeg)





