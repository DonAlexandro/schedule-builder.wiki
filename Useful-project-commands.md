## `devBuild`
Builds and starts containers for the development

## `devStart`
Starts containers for the development

## `devDown`
Shutdowns development containers

## `prodBuild`
Builds and starts containers for the production

## `prodStart`
Starts containers for the production

## `prodDown`
Shutdowns production containers

## `runMigration`
Creates and runs the migration

**Parameters:**
* `MIGRATION_NAME` - provide the parameter after the function name

**Examples:**

`runMigration update_schedules_table`

## `createMigration` 
Creates a migration. Useful in case you need to modify the SQL query of the migration before it's run

**Parameters:**
* `MIGRATION_NAME` - provide the parameter after the function name

**Examples:**

`createMigration update_teachers_table`