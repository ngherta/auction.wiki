These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

# Backend application

## Install the database
1. Install PostgreSQL 13.
2. Create a database using pgAdmin or DBeaver.
3. Create a schema in your database called **public**.

## Run the project
1. Install IntelliJ IDEA, any version.
2. Make sure Maven will resolve and download all of the dependencies.
3. Make some adjustments to **application.properties** file regarding database connection configuration, which is located in ..backend\src\main\resources
* Connection url for database on port 5432
`spring.datasource.url=jdbc:postgresql://localhost:5432/postgres`
* Username and password
`spring.datasource.username=postgres`
`spring.datasource.password=postgres`





