The **LOT** project uses a database migration framework called: **Liquibase**

## How Liquibase Works
* In the Liquibase world, a change is called a changeSet.
* databaseChangelogs can include changeSets, which are unique. Each changeSet has it's own id and author.
* Liquibase creates 2 new tables in the database: databasechangelog and databasechangeloglock, both of which are used to save and keep track of all the changesets that have been executed.
* All the changeSets are written in the XML format, following the standard Liquibase syntax.
* Each databaseChangelog is written in a separate file, and a master file is required to specify which databaseChangelogs will be executed.
* Liquibase has good integration with Spring-boot and works out-of-the-box
* Liquibase offers the possibility to rollback. In case some operation in a changeSet failed to execute, the entire changeSet is rollback-ed. If the rollback is wrong, the application fails. It is possible to rollback a certain amount of changeSets and rollback to a specific date.

## How to use
* Add a changeSet in `..auction\backend\src\main\resources\db\migration` . You can use pure SQL or Liquibase’s own DSL.
* Include the changeSet in Liquibase master (this is the main file used by Liquibase as the ChangeLog, which should point to your changeSets files) which is located `..auction\backend\src\main\resources\db\migration\migration.xml` .

For writing the migration itself, you can check out the migrations as an example, or read the [Liquibase documentation](https://docs.liquibase.com/change-types/home.html).