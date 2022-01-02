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

# Frontend application

1. You can use an IDE if you want (WebStorm), but you can do just fine without one.
2. Install latest version of NodeJS and npm.
3. Install latest version of Vue CLI (latest version is 4.5.x)
4. Go to auction directory, and open a CMD.
5. Run command "npm install" to install all the required libraries locally.
6. Run command "vue-cli-service serve" to run the application. When it is up, navigate to `localhost:8081/` (you can change port number in "vue.config")