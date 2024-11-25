# **Model Documentation**

---

## **User Model**

### **Purpose:**
The `User` model represents a user in the system. It handles user authentication, data management, and roles/permissions for accessing various parts of the application.

### **Fields:**
- **id (integer)**: The unique identifier for each user.
- **firstname (string)**: The first name of the user.
- **lastname (string)**: The last name of the user.
- **email (string)**: The user's email address.
- **password (string)**: The password used for authentication (hashed).
- **email_verified_at (timestamp)**: The timestamp when the user's email was verified.
- **created_at (timestamp)**: The timestamp when the user record was created.
- **updated_at (timestamp)**: The timestamp when the user record was last updated.
- **remember_token (string)**: The token used for "remember me" functionality.

### **Relationships:**
- **Roles**: A user can have one or more roles (many-to-many relationship).
  - `User` has a `many-to-many` relationship with `Role`.
  - Relationship defined through the `role_user` pivot table.
  
- **Permissions**: A user can have many permissions through their roles (many-to-many relationship).
  - A `User` has many `Permissions` through the `Role` model.

### **Methods:**
- **hasRole($role)**: Determines if the user has a specific role.
- **hasPermission($permission)**: Checks if the user has a specific permission.

---

## **Role Model**

### **Purpose:**
The `Role` model represents a specific role that can be assigned to a user, granting them access to certain permissions. Roles help manage and categorize users based on their responsibilities within the system.

### **Fields:**
- **id (integer)**: The unique identifier for each role.
- **name (string)**: The name of the role (e.g., "admin", "editor", "viewer").
- **description (text)**: A brief description of the role's purpose.
- **created_at (timestamp)**: The timestamp when the role record was created.
- **updated_at (timestamp)**: The timestamp when the role record was last updated.

### **Relationships:**
- **Users**: A role can be assigned to many users (many-to-many relationship).
  - `Role` has a `many-to-many` relationship with `User` through the `role_user` pivot table.
  
- **Permissions**: A role can have many permissions (many-to-many relationship).
  - `Role` has a `many-to-many` relationship with `Permission`.

### **Methods:**
- **users()**: Returns all users who have been assigned this role.
- **permissions()**: Returns all permissions associated with this role.

---

## **Permission Model**

### **Purpose:**
The `Permission` model represents specific permissions that can be granted to a role or user. Permissions define what a user can do within the application (e.g., create, read, update, delete data).

### **Fields:**
- **id (integer)**: The unique identifier for each permission.
- **name (string)**: The name of the permission (e.g., "view data", "create data").
- **description (text)**: A brief description of what the permission allows.
- **created_at (timestamp)**: The timestamp when the permission record was created.
- **updated_at (timestamp)**: The timestamp when the permission record was last updated.

### **Relationships:**
- **Roles**: A permission can be assigned to many roles (many-to-many relationship).
  - `Permission` has a `many-to-many` relationship with `Role`.

### **Methods:**
- **roles()**: Returns all roles that have this permission.
  
---

## **Invite Model**

### **Purpose:**
The `Invite` model represents an invite that is sent to potential users to join the system. Invites may contain an invitation token and can be used to register users.

### **Fields:**
- **id (integer)**: The unique identifier for each invite.
- **email (string)**: The email address of the invited user.
- **token (string)**: A unique token used for the invite process.
- **used (boolean)**: Whether the invite has been used or not.
- **created_at (timestamp)**: The timestamp when the invite was created.
- **updated_at (timestamp)**: The timestamp when the invite was last updated.

### **Relationships:**
- **User**: An invite is related to a user who will use it to register (optional, based on usage).

### **Methods:**
- **isUsed()**: Checks whether the invite has been used or not.
- **generateToken()**: Generates a new unique token for the invite.

---

### Conclusion

This documentation provides a detailed overview of the models in your Laravel project. Each model is responsible for representing and managing different aspects of your application, such as user management, roles and permissions, orders, and data tables. Understanding these models will help developers work effectively with the application's data structure and relationships.

---