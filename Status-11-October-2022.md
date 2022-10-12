* continued work on setting up databases
* finished creating databases for time being
[Link to Databases Entity Relationship Diagram Image](https://drive.google.com/file/d/1-BInWD6znsqbqWe81S_FGl95eRJozUbw/view?usp=sharing)
* updated pom.xml file
* working on ConnectionUtil.java. At first I was unable to establish connection. But after using Dan's Demo and this convention:
 ``jdbc:postgresql://<host>:<port>/<dbname>?user=<username>&password=<password>``
and this tutorial:
``https://devcenter.heroku.com/articles/connecting-to-relational-databases-on-heroku-with-java#using-the-jdbc_database_url``
I successfully connected my database.