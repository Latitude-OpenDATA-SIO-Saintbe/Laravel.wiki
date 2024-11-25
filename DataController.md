DataController

The DataController class handles operations related to database tables and rows. It interacts with two PostgreSQL databases: the primary database and a secondary database named users_invites. The controller provides methods for retrieving, creating, updating, and deleting data from specified tables in either of the databases.
Methods:
listTables()

    Description: Retrieves and returns a list of tables from both the primary and secondary databases. It excludes unauthorized tables like migrations, sessions, cache, and others.
    Return Type: \Illuminate\Http\JsonResponse
    HTTP Status Codes:
        200: Successfully returns a list of tables.

fetchData($table)

    Description: Fetches and returns data from the specified table in either the primary or secondary database. If the table does not exist in both databases, a 404 error is returned.
    Parameters:
        $table: The name of the table from which to fetch data.
    Return Type: \Illuminate\Http\JsonResponse
    HTTP Status Codes:
        200: Successfully fetches data from the table.
        404: Table not found in both databases.

createRow(Request $request, $table)

    Description: Validates and inserts a new row into the specified table in either the primary or secondary database. Validation rules are dynamically generated based on the table's columns.
    Parameters:
        $request: The request object containing the data to be inserted.
        $table: The name of the table to insert the data into.
    Return Type: \Illuminate\Http\JsonResponse
    HTTP Status Codes:
        200: Successfully inserts a new row.
        404: Table not found in both databases.
        422: Validation errors or duplicate entry for a unique field.
        500: Database error.

updateRow(Request $request, $table, $id)

    Description: Validates and updates an existing row in the specified table in either the primary or secondary database. The row is identified by the id field or Id based on the table name.
    Parameters:
        $request: The request object containing the data to be updated.
        $table: The name of the table to update.
        $id: The ID of the row to update.
    Return Type: \Illuminate\Http\JsonResponse
    HTTP Status Codes:
        200: Successfully updates the row.
        404: Row not found in both databases.
        422: Validation errors or no valid data to update.

deleteRow($table, $id)

    Description: Deletes a row from the specified table in either the primary or secondary database. The row is identified by the id field or Id based on the table name.
    Parameters:
        $table: The name of the table to delete the row from.
        $id: The ID of the row to delete.
    Return Type: \Illuminate\Http\JsonResponse
    HTTP Status Codes:
        200: Successfully deletes the row.
        404: Row not found in both databases.

Detailed Class Explanation:

The DataController class is primarily responsible for handling CRUD (Create, Read, Update, Delete) operations for data within the PostgreSQL databases. The class supports operations on tables within two databases:

    Primary Database (pgsql)
    Secondary Database (pgsql_metheo)

The controller includes the following key functionalities:

    List Tables: The listTables() method retrieves a list of all available tables from both databases, filtering out unauthorized tables.
    Fetch Data: The fetchData() method retrieves data from a specific table in either of the two databases, depending on its existence.
    Create Row: The createRow() method inserts a new row into a table. Validation rules are dynamically generated based on the table's structure.
    Update Row: The updateRow() method updates an existing row in a specified table. The row is identified by its primary key (id or Id depending on the table).
    Delete Row: The deleteRow() method removes a row from the specified table.

Error Handling:

The controller includes robust error handling for scenarios such as:

    Table not found (404).
    Row not found (404).
    Validation errors (422).
    Database errors, such as unique constraint violations or other query exceptions (500).

Security Considerations:

    Unauthorized tables are excluded from the list of available tables in the listTables() method.
    Validation rules ensure that only valid data can be inserted or updated.
    Specific primary keys are used to identify rows to prevent unauthorized data modifications.

Example Usage:
List Tables:

GET /api/tables

    Returns a list of table names (excluding unauthorized tables).

Fetch Data from a Table:

GET /api/data/{table}

    Fetches data from the specified table in the database.

Create a New Row:

POST /api/data/{table}

    Creates a new row in the specified table. The request body should contain the data for the new row.

Update a Row:

PUT /api/data/{table}/{id}

    Updates an existing row in the specified table. The request body should contain the data to update.

Delete a Row:

DELETE /api/data/{table}/{id}

    Deletes a row from the specified table.

This controller provides a flexible and efficient way to manage database records across two PostgreSQL databases while ensuring proper error handling and data validation.