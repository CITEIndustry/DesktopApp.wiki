**Server API**
That connects to the app
We have a "Server.java" class that upon receiving a message will compare whether we should send components or a commit. To send the confirmation we will receive a string from the application
of text coded in a certain way, the server will extract the necessary components and compare the credentials sent with the database, if it finds a user with these
credentials will make a broadcast that says that everything is fine to start the application, if not it will say that there is an error and will cut the connection.