# PasswordResetLinkController Documentation

The `PasswordResetLinkController` is responsible for handling requests related to password reset links, allowing users to reset their forgotten passwords. It provides methods for sending password reset links and validating the reset process.

## Methods

### `sendResetLinkEmail(Request $request)`
Sends a password reset link to the user's email address. This method validates the provided email address, generates a password reset token, and sends an email with the reset link.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the email address for which to send the reset link.

#### Validation:
- The reset request must include:
  - `email`: A valid email address associated with a registered user.

#### Returns:
- A JSON response indicating whether the password reset link was successfully sent or an error message if the email is not found or the request is invalid.

#### Example:
```json
{
  "message": "Password reset link sent to your email address."
}
```

### `resetPassword(Request $request)`
Handles the password reset process by validating the token and resetting the user's password. The user must provide the token they received via email and a new password.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the password reset token and the new password.

#### Validation:
- The reset request must include:
  - `token`: The password reset token received in the email.
  - `email`: The email address of the user.
  - `password`: The new password.
  - `password_confirmation`: The confirmation of the new password.

#### Returns:
- A JSON response confirming the password has been reset successfully or an error message if the token is invalid or the passwords do not match.

#### Example:
```json
{
  "message": "Password has been reset successfully."
}
```

### `validateResetLink(Request $request)`
Validates the password reset token and ensures that the link has not expired or been tampered with. This method checks the token's validity before allowing the user to proceed with resetting their password.

#### Parameters:
- `$request` (Request): The incoming HTTP request containing the reset token and email.

#### Validation:
- The request must include:
  - `token`: The password reset token received in the email.
  - `email`: The email address of the user.

#### Returns:
- A JSON response indicating whether the reset link is valid or an error message if the token is invalid or expired.

#### Example:
```json
{
  "message": "Reset link is valid."
}
```

## Error Handling
The controller includes error handling for:
- Invalid email addresses or non-existent users.
- Invalid or expired password reset tokens.
- Mismatched password and password confirmation fields.
- Server errors (e.g., failure to send email or token generation issues).

## Example Usage

### Request Password Reset Link
```http
POST /api/password/email
{
  "email": "user@example.com"
}
```

### Validate Reset Link
```http
POST /api/password/validate
{
  "email": "user@example.com",
  "token": "reset-token-here"
}
```

### Reset Password
```http
POST /api/password/reset
{
  "email": "user@example.com",
  "token": "reset-token-here",
  "password": "newpassword123",
  "password_confirmation": "newpassword123"
}
```

## Notes
- The password reset link is typically sent via email to the user with an expiration time (e.g., 60 minutes).
- The user must confirm their password by entering it twice (password and password confirmation) during the reset process.
- Passwords are securely hashed before being stored.
- The password reset token is temporary and has a limited lifespan for security reasons.
```

This markdown documentation covers the key functionalities of the `PasswordResetLinkController`, including sending reset links, validating them, and resetting the password. It provides parameters, validation rules, examples, and possible responses for each method.