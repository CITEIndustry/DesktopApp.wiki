A. **DatabaseIndustrialUser**
The database will consist of three tables User, Snapshot and Components.
The table user has the attributes:
  - 1. Id: It is the numerical primary key that is autoincreased.
  - 2. Name: A varchar where we document the user's name.
  - 3. Hash: A varchar that contains the password made a hash, mixed with randomly generated salt and pepper, to know the password we have to access the 
       salt and the pepper on the other two databases, "DatabaseIndustrialSalt" and "DatabaseIndustrialPepper".
The table Snapshot has the attributes:
  - 1. Id: It is the numerical primary key that is autoincreased.
  - 2. Day: A variable type datetime that saves the day and the hour the snapshot was made.
  - 3. idUser: A foreign key related to the table "User" that saves the id of the user that made the snapshot.
The table Components has the attributes:
  - 1. Component: It's a varchar that saves the type of component, the block where it belongs to and all of his attributes separated by "::", so we can 
       access this information later.
  - 2. idSnapshot: It's a foreign key related to the table "Snapshot" that relates the component with the snapshot that it belongs to.
B. **DatabaseIndustrialSalt**
This database only has the table "Salt" that contains two attributes, the id from the salt and the salt that we added to the passwords from the users, the id from each element of the table will be the same as the id from the user of which we are saving the salt.
C. **DatabaseIndustrialPepper**
This database only has the table "Pepper" that contains two attributes, the id from the pepper and the pepper that we added to the passwords from the users, the id from each element of the table will be the same as the id from the user of which we are saving the pepper.
The database comes with two test users with id: 1, name: "Enric" with password: 1234 and id: 2, name: "Lluis" with password: 4321
To get the databases you must run the "createDatabase.java" program and you must have the "utilsSQLite.java" program in the same space to call functions.
Once "createDatabase.java" has been executed there will be in its same folder three documents, "databaseIndustrialUser.db", "databaseIndustrialSalt.db" and "databaseIndustrialPepper.db".