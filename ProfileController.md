# **ProfileController Documentation**

---

The `ProfileController` is responsible for managing user profiles, allowing users to view and update their profile information, as well as change their passwords. The controller uses Inertia.js to render views and provides methods for managing profile data securely.

---

## **Controller Overview**

The `ProfileController` provides the following key functionality:

1. **Viewing the user's profile** (`show` method).
2. **Updating the user's profile** (`update` method).
3. **Changing the user's password** (`updatePassword` method).

The controller utilizes `Inertia` for rendering views and is integrated with Laravel's built-in authentication system to manage the user's data.

---

## **Routes**

- **GET /profile** - Displays the user's profile page (handled by the `show` method).
- **POST /profile** - Updates the user's profile information (handled by the `update` method).
- **POST /profile/password** - Changes the user's password (handled by the `updatePassword` method).

---

## **Methods**

### **1. `show(Request $request)`**

#### **Purpose:**
This method retrieves and displays the authenticated user's profile information, including their manager's details and roles.

#### **Parameters:**
- **$request**: The HTTP request object. It is used to access the authenticated user's data.

#### **Process:**
- The `show` method retrieves the authenticated user’s profile.
- It loads the user’s associated `manager` and `roles` relationships.
- Extracts the user's role and assigns it to `$roleName`.
- Passes the user's information and role to the `Inertia::render()` method to display the profile view.

#### **Expected Output:**
Returns an Inertia response that renders the `Profile` component, passing the following data:
- **user**: The authenticated user's profile data, including the manager's name and role.
- **role**: The name of the user's first role.
- **manager**: The manager's details, including their name and role (if the user has a manager assigned).

#### **Example:**
```json
{
  "user": {
    "id": 1,
    "firstname": "John",
    "lastname": "Doe",
    "email": "john.doe@example.com"
  },
  "role": "admin",
  "manager": {
    "name": "Jane Smith",
    "role": "manager"
  }
}
```

---

### **2. `update(Request $request)`**

#### **Purpose:**
This method allows the authenticated user to update their profile information, including their first name, last name, and email.

#### **Parameters:**
- **$request**: The HTTP request object that contains the new profile data.

#### **Validation:**
- **firstname**: Must be a string and cannot exceed 255 characters.
- **lastname**: Must be a string and cannot exceed 255 characters.
- **email**: Must be a valid email address and cannot exceed 255 characters.

#### **Process:**
- The method validates the incoming data using `validate()`.
- If the validation passes, the user's profile information is updated using the `update()` method on the `user` model.
- Redirects the user back to the profile page with a success message upon successful update.

#### **Expected Output:**
- A redirect to the user's profile page with a success message.

#### **Possible Exceptions:**
- **ValidationException**: Thrown if any of the profile fields fail validation.

---

### **3. `updatePassword(Request $request)`**

#### **Purpose:**
This method allows the authenticated user to update their password. It validates the current password and ensures that the new password meets the specified criteria.

#### **Parameters:**
- **$request**: The HTTP request object containing the current and new password.

#### **Validation:**
- **current_password**: Requires the user to provide their current password. This is validated by checking if it matches the stored password.
- **new_password**: Must be at least 8 characters long and confirmed.

#### **Process:**
- The current password is validated by checking if it matches the user's stored password using `Hash::check()`.
- If the current password is correct, the new password is hashed using `Hash::make()` and saved to the user model.
- Redirects the user back to the profile page with a success message upon successful password update.

#### **Expected Output:**
- A redirect to the previous page with a status message indicating the password was updated successfully.

#### **Possible Exceptions:**
- **ValidationException**: Thrown if the provided passwords fail validation.
- **AuthenticationException**: Thrown if the current password is incorrect.

---

## **Middleware**

The methods in `ProfileController` are subject to the following middleware:

1. **Auth Middleware**: Ensures that the user is authenticated before they can access the profile methods.
2. **Verified Middleware**: Ensures that the user's email address is verified before they can access the profile methods.

---

## **Example Request & Response**

### **Request to Update Profile:**

**Endpoint:** `POST /profile`

**Body:**
```json
{
  "firstname": "John",
  "lastname": "Doe",
  "email": "john.doe@example.com"
}
```

**Response:**
```json
{
  "redirect": "/profile",
  "message": "Profile updated successfully."
}
```

---

## **Usage Example**

```php
// To update the user's profile:
public function updateProfile(Request $request)
{
    // Validate and update profile
    $validatedData = $request->validate([
        'firstname' => 'required|string|max:255',
        'lastname' => 'required|string|max:255',
        'email' => 'required|string|email|max:255',
    ]);
    auth()->user()->update($validatedData);

    return redirect()->route('profile.show')->with('success', 'Profile updated successfully.');
}
```

---

## **Conclusion**

The `ProfileController` is responsible for managing all aspects of a user's profile, including displaying, updating personal information, and changing passwords. It leverages Laravel’s built-in validation and authentication features and renders views using Inertia.js.