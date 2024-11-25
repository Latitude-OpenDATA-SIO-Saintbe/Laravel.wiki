# RegisteredUserController Documentation

The `RegisteredUserController` is responsible for handling operations related to registered users within the application. It provides methods for user authentication, registration, profile management, and updating user information.

## Methods

### `register(Request $request)`
Handles the user registration process. This method validates the incoming request data, creates a new user, and stores them in the database.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the registration data.

#### Validation:
- The registration request must include:
  - `name`: A string containing the user's name.
  - `email`: A valid email address.
  - `password`: A strong password (at least 8 characters).
  - `password_confirmation`: A confirmation of the password.

#### Returns:
- A JSON response with the newly created user's details or an error message if validation fails.

#### Example:
```json
{
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
}
```

### `login(Request $request)`
Handles the login process for registered users. This method verifies the user's credentials and generates an authentication token for the user.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the login credentials.

#### Validation:
- The login request must include:
  - `email`: The user's registered email address.
  - `password`: The user's password.

#### Returns:
- A JSON response with an authentication token upon successful login or an error message if the credentials are invalid.

#### Example:
```json
{
  "message": "Login successful",
  "token": "user-authentication-token"
}
```

### `logout(Request $request)`
Logs out the user by invalidating the current authentication token.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the user's authentication token.

#### Returns:
- A JSON response confirming the logout or an error message if the logout process fails.

#### Example:
```json
{
  "message": "Logout successful"
}
```

### `updateProfile(Request $request)`
Allows the authenticated user to update their profile information, such as their name or email.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the updated profile data.

#### Validation:
- The profile update request may include:
  - `name`: The new name of the user.
  - `email`: The new email address (if changed).
  - `password`: The new password (if changed).
  - `password_confirmation`: The confirmation of the new password (if changed).

#### Returns:
- A JSON response with the updated user details or an error message if the validation fails.

#### Example:
```json
{
  "message": "Profile updated successfully",
  "user": {
    "id": 1,
    "name": "John Doe Updated",
    "email": "john.doe.updated@example.com"
  }
}
```

### `deleteAccount(Request $request)`
Deletes the authenticated user's account from the system.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the user's authentication token.

#### Returns:
- A JSON response confirming the account deletion or an error message if the deletion fails.

#### Example:
```json
{
  "message": "Account deleted successfully"
}
```

## Error Handling
The controller includes error handling for:
- Invalid data or validation errors (e.g., missing required fields).
- Authentication errors (e.g., invalid login credentials).
- Authorization errors (e.g., trying to access unauthorized routes).
- General server errors (e.g., database failures).

## Example Usage

### Register a New User
```http
POST /api/register
{
  "name": "Jane Doe",
  "email": "jane.doe@example.com",
  "password": "securepassword",
  "password_confirmation": "securepassword"
}
```

### Login a Registered User
```http
POST /api/login
{
  "email": "jane.doe@example.com",
  "password": "securepassword"
}
```

### Update User Profile
```http
PUT /api/user/profile
{
  "name": "Jane Doe Updated",
  "email": "jane.doe.updated@example.com"
}
```

### Delete User Account
```http
DELETE /api/user
```

## Notes
- All authentication-related endpoints require the user to be authenticated with a valid token.
- Profile update and account deletion endpoints are protected and only available to authenticated users.
- Passwords are hashed before storage for security purposes.
```

This markdown documentation provides an overview of the `RegisteredUserController` methods, parameters, validation rules, and response examples.