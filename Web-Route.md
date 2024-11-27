# Laravel Project Routes Documentation

This document outlines the routes of the Laravel project, describing the required HTTP methods, the expected input (including parameters), what models are involved, possible exceptions, and other relevant details.

---

## Route Overview

The application follows the standard RESTful conventions, with routes handling the core user registration, authentication, and session management. Each route is mapped to a controller method, which processes the request and returns the appropriate response.

---

## 1. **GET `/register`**
### Purpose:
This route renders the registration page for the user.

### Requirements:
- No authentication required.
- The route will include the registration form where the user enters their details (first name, last name, email, password).

### Method: 
- **GET**

### Expected:
- A view (`register`) is returned containing the form.

### Possible Exceptions:
- None.

---

## 2. **POST `/register`**
### Purpose:
Handles the user registration request. This route processes the data submitted from the registration form, including the invitation token.

### Requirements:
- The request must include the following data:
  - `firstname` (string, required)
  - `lastname` (string, required)
  - `email` (string, required, valid email format)
  - `password` (string, required, minimum 8 characters)
  - `password_confirmation` (string, required, matches `password`)
  - `token` (string, optional if not token-based registration)

### Method:
- **POST**

### What can be passed:
- `firstname`, `lastname`, `email`, `password`, `password_confirmation`, and `token`.

### Expected:
- A new user is created in the database, and an authentication session is initiated.
- If the request is successful, the user is redirected to the login page or another appropriate page.

### Models Involved:
- **User**: The user model is populated with the registration data.

### Possible Exceptions:
- **ValidationException**: If any field does not meet the validation requirements, a validation error is returned, and the user will be prompted to fix their input (e.g., invalid email, mismatched passwords).
- **TokenNotFoundException**: If the token is invalid or missing when required, an exception is thrown and an error message is returned.

---

## 3. **GET `/login`**
### Purpose:
Renders the login page for users who already have an account.

### Requirements:
- No authentication required.
- Displays the login form with fields for email and password.

### Method:
- **GET**

### Expected:
- A view (`login`) is returned containing the login form.

### Possible Exceptions:
- None.

---

## 4. **POST `/login`**
### Purpose:
Handles the login request and authenticates the user.

### Requirements:
- The request must include:
  - `email` (string, required, valid email format)
  - `password` (string, required)

### Method:
- **POST**

### What can be passed:
- `email`, `password`.

### Expected:
- If the login credentials are correct, the user is authenticated and redirected to the dashboard or home page.
- If the credentials are incorrect, an error message is returned, and the user is prompted to try again.

### Models Involved:
- **User**: The user model is checked for a matching email and hashed password.

### Possible Exceptions:
- **AuthenticationException**: If the user does not exist or the password does not match, an authentication failure occurs.

---

## 5. **POST `/logout`**
### Purpose:
Logs the user out of the application by invalidating their session.

### Requirements:
- User must be authenticated to log out.

### Method:
- **POST**

### What can be passed:
- No input data is required.

### Expected:
- The user session is destroyed, and the user is redirected to the login page.

### Models Involved:
- **Session**: The session is destroyed, and the user's authentication state is cleared.

### Possible Exceptions:
- **UnauthenticatedException**: If the user is not authenticated, an exception is thrown, preventing logout.

---

## 6. **GET `/password/reset`**
### Purpose:
Renders the password reset request form.

### Requirements:
- No authentication required.
- Users must have a registered email to reset their password.

### Method:
- **GET**

### Expected:
- A view (`password_reset`) is returned, where the user can enter their email to request a password reset link.

### Possible Exceptions:
- None.

---

## 7. **POST `/forgot-password`**
### Purpose:
Sends a password reset link to the user's registered email address.

### Requirements:
- The request must include:
  - `email` (string, required, valid email format)

### Method:
- **POST**

### What can be passed:
- `email`.

### Expected:
- If the email exists in the system, a password reset link is sent to the user.
- If the email does not exist, an error message is returned, notifying the user that no account was found for that email.

### Models Involved:
- **User**: The user model is queried to find the account associated with the provided email.

### Possible Exceptions:
- **ModelNotFoundException**: If no user is found for the provided email, this exception is thrown.

---

## 8. **GET `/reset-password/{token}`**
### Purpose:
Renders the password reset form where users can reset their password using the token received via email.

### Requirements:
- A valid password reset token must be provided in the URL.
- No authentication required.

### Method:
- **GET**

### Expected:
- A view (`reset_password`) is returned, allowing the user to input a new password and confirm it.

### Possible Exceptions:
- **InvalidTokenException**: If the reset token is invalid or expired, the user is shown an error message indicating that the token is invalid.

---

## 9. **POST `/reset-password`**
### Purpose:
Resets the user's password after validating the reset token.

### Requirements:
- The request must include:
  - `email` (string, required, valid email format)
  - `password` (string, required, minimum 8 characters)
  - `password_confirmation` (string, required, matches `password`)
  - `token` (string, required)

### Method:
- **POST**

### What can be passed:
- `email`, `password`, `password_confirmation`, `token`.

### Expected:
- If the token is valid, the user's password is updated, and they are redirected to the login page to authenticate with the new password.

### Models Involved:
- **User**: The user model is updated with the new password, which is hashed and saved.

### Possible Exceptions:
- **ValidationException**: If any field is invalid (e.g., weak password, mismatched passwords).
- **InvalidTokenException**: If the reset token is invalid or expired.

---

## 10. **GET `/dashboard`**
### Purpose:
Renders the authenticated user’s dashboard page.

### Requirements:
- The user must be authenticated and have permission ('can:view dashboard').

### Method:
- **GET**

### Expected:
- A view (`dashboard`) is returned, displaying personalized information and user options.

### Possible Exceptions:
- **UnauthenticatedException**: If the user is not logged in, they will be redirected to the login page.

---

## 11. **GET `/profile`**
### Purpose:
Renders the user's profile page where they can view and update their personal information.

### Requirements:
- The user must be authenticated and have permission ('can:view dashboard').

### Method:
- **GET**

### Expected:
- A view (`user_profile`) is returned, showing the user’s profile details and allowing updates.

### Possible Exceptions:
- **UnauthenticatedException**: If the user is not logged in, they will be redirected to the login page.

Authenticated Routes (Auth, Verified, and Permission Middleware)
1. POST /logout
Purpose:

Logs out the authenticated user, invalidating their session.
Requirements:

    The user must be authenticated.
    The user must be logged in to initiate the logout process.

Method:

    POST

Expected:

    The user is logged out, and their session is destroyed. The user will be redirected to the homepage or the login page, depending on the configuration.

Possible Exceptions:

    UnauthenticatedException: If the user is not authenticated, they will be redirected to the login page.

API Routes for Data Management (Throttle Middleware)
2. GET /api/data
Purpose:

Lists all available data tables in the application. This route is typically used to provide a list of tables for data management purposes.
Requirements:

    The user must be authenticated.
    The user must have the 'view data' permission to view the data tables.

Method:

    GET

What can be passed:

    No parameters required.

Expected:

    A JSON response containing a list of available data tables.

Possible Exceptions:

    UnauthenticatedException: If the user is not authenticated, they will receive an error response.
    AuthorizationException: If the user does not have the 'view data' permission, they will be denied access.

3. GET /api/data/{table}
Purpose:

Fetches data from a specific table. This route is used to retrieve data from a table in the database.
Requirements:

    The user must be authenticated.
    The user must have the 'view data' permission for the specified table.

Method:

    GET

What can be passed:

    table (string, required): The name of the table to fetch data from.

Expected:

    A JSON response containing the data from the specified table.

Possible Exceptions:

    ModelNotFoundException: If the specified table does not exist.
    UnauthenticatedException: If the user is not authenticated, they will receive an error response.
    AuthorizationException: If the user does not have the 'view data' permission for the table, they will be denied access.

4. POST /api/data/{table}
Purpose:

Creates a new row in a specific data table. This route is used to insert data into a table.
Requirements:

    The user must be authenticated.
    The user must have the 'create data' permission for the specified table.
    The request body must contain the data to be inserted into the table (this will depend on the table's structure).

Method:

    POST

What can be passed:

    table (string, required): The name of the table to insert data into.
    Data fields (variable): The fields of the table that need to be populated (e.g., column names and values).

Expected:

    A JSON response with the newly created row's data, including an ID field generated for the new entry.

Possible Exceptions:

    ValidationException: If the data sent in the request does not meet the validation requirements for the table.
    ModelNotFoundException: If the specified table does not exist.
    UnauthenticatedException: If the user is not authenticated.
    AuthorizationException: If the user does not have the 'create data' permission for the table.

5. PUT /api/data/{table}/{id}
Purpose:

Updates a row in a specific data table. This route is used to modify data in an existing record.
Requirements:

    The user must be authenticated.
    The user must have the 'edit data' permission for the specified table.
    The request body must contain the data to update in the specified row.

Method:

    PUT

What can be passed:

    table (string, required): The name of the table to update data in.
    id (integer, required): The unique identifier of the row to update.
    Data fields (variable): The fields of the table to be updated (e.g., column names and new values).

Expected:

    A JSON response with the updated row's data.

Possible Exceptions:

    ValidationException: If the data sent in the request does not meet the validation requirements for the table.
    ModelNotFoundException: If the specified table or row does not exist.
    UnauthenticatedException: If the user is not authenticated.
    AuthorizationException: If the user does not have the 'edit data' permission for the table or row.

6. DELETE /api/data/{table}/{id}
Purpose:

Deletes a row in a specific data table. This route is used to remove a record from the table.
Requirements:

    The user must be authenticated.
    The user must have the 'delete data' permission for the specified table.
    The specified id must correspond to an existing row in the table.

Method:

    DELETE

What can be passed:

    table (string, required): The name of the table from which to delete data.
    id (integer, required): The unique identifier of the row to delete.

Expected:

    A JSON response confirming the deletion of the row.

Possible Exceptions:

    ModelNotFoundException: If the specified table or row does not exist.
    UnauthenticatedException: If the user is not authenticated.
    AuthorizationException: If the user does not have the 'delete data' permission for the table or row.

Invite Creation Route
7. POST /invite/create
Purpose:

Creates an invite, which can be sent to potential users to join the system. This route is typically used to invite new users via an invitation.
Requirements:

    The user must be authenticated.
    The user must have the 'can invite' permission.

Method:

    POST

What can be passed:

    No parameters required directly in the route. The request body may contain details such as email or user role, depending on how the invite is configured.

Expected:

    A response indicating whether the invite was successfully created, potentially with an invite code or link.

Possible Exceptions:

    UnauthenticatedException: If the user is not authenticated.
    AuthorizationException: If the user does not have the 'can invite' permission to create invites.
    ValidationException: If the request data is invalid (e.g., invalid email).

---

## Conclusion

This route documentation provides an overview of the various routes involved in the Laravel project, detailing the purpose, expected input, models, and exceptions for each route. The project ensures secure authentication and registration processes, as well as user-friendly interfaces for login, profile management, and password resetting. Proper error handling is in place to guide users when something goes wrong.