# NewPasswordController Documentation

The `NewPasswordController` is responsible for handling the process of setting a new password for a user. This controller is used when a user has successfully verified their identity (e.g., via email or other authentication methods) and is ready to set a new password.

## Methods

### `store(Request $request)`
Sets a new password for the user. This method is called when the user submits a new password after verifying their identity. It validates the new password, updates the user's password in the database, and returns a success message.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the new password data.

#### Validation:
- The request must include:
  - `password`: The new password the user wishes to set. It must meet the application's password requirements (e.g., minimum length, complexity).
  - `password_confirmation`: The confirmation of the new password. This must match the `password` field.

#### Returns:
- A JSON response indicating whether the new password has been successfully set, or an error message if the passwords do not match or the password is invalid.

#### Example:
```json
{
  "message": "Your password has been successfully updated."
}
```

### `showForm(Request $request)`
Displays the password reset form to the user. This method is used to show the form where the user will enter their new password and confirm it.

#### Parameters:
- `$request` (Request): The incoming HTTP request, which contains the necessary details to verify the user's identity (e.g., token, email, or user ID).

#### Returns:
- A view or a JSON response containing the form for the user to input their new password.

#### Example:
```json
{
  "form": "Password reset form"
}
```

## Error Handling
The controller includes error handling for:
- Invalid or mismatched passwords.
- Passwords not meeting the required complexity (e.g., length, special characters).
- Server errors or issues with updating the user's password.

## Example Usage

### Submit New Password
```http
POST /api/password/new
{
  "password": "newpassword123",
  "password_confirmation": "newpassword123"
}
```

### Display Password Reset Form
```http
GET /api/password/new
{
  "token": "reset-token-here",
  "email": "user@example.com"
}
```

## Notes
- The new password must be securely hashed before being stored in the database.
- Passwords must meet the defined security requirements (e.g., length, complexity) to ensure they are strong.
- The reset link used in this process is time-sensitive and will expire after a set period.
- The user is required to enter and confirm their password to ensure they have entered it correctly.
```

This markdown documentation covers the `NewPasswordController`, outlining its methods, validation rules, error handling, and example usage for resetting a user's password.