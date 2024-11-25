# React Login and Register Documentation

This documentation covers the React components for user login and registration functionality. These components allow users to authenticate and create accounts within the application.

## Components Overview

### Login Component

The **Login** component is responsible for authenticating users by verifying their credentials and logging them into the application.

### Register Component

The **Register** component is responsible for creating a new user account. It collects user information (such as name, email, and password) and sends the data to the backend for registration.

---

## Login Component

The **Login** component handles user authentication. Upon successful login, the user will be granted access to the application.

### Features:
- Accepts user email and password.
- Submits a login request to the backend API.
- Handles validation for required fields and login errors.
- Stores authentication token (if login is successful).
  
### Code Example:
```jsx
import React, { useState } from 'react';
import axios from 'axios';

const Login = ({ onLoginSuccess }) => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleLogin = async (event) => {
    event.preventDefault();

    try {
      const response = await axios.post('/api/login', { email, password });
      localStorage.setItem('token', response.data.token);  // Store the authentication token
      onLoginSuccess();  // Callback function after successful login
    } catch (err) {
      setError('Invalid credentials or server error.');
    }
  };

  return (
    <form onSubmit={handleLogin}>
      <h2>Login</h2>
      <div>
        <label>Email</label>
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Password</label>
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>
      {error && <p className="error">{error}</p>}
      <button type="submit">Login</button>
    </form>
  );
};

export default Login;
```

### Key Props:
- `onLoginSuccess`: A callback function that is triggered after successful login. Typically, this could be used to navigate the user to the main app page or update the app's authentication state.

---

## Register Component

The **Register** component is used to register new users. It accepts user data, validates the input, and sends the registration request to the backend API.

### Features:
- Collects user data such as name, email, and password.
- Handles form validation and displays error messages if the data is invalid.
- Sends registration data to the backend for account creation.
  
### Code Example:
```jsx
import React, { useState } from 'react';
import axios from 'axios';

const Register = ({ onRegisterSuccess }) => {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleRegister = async (event) => {
    event.preventDefault();

    try {
      const response = await axios.post('/api/register', { name, email, password });
      onRegisterSuccess();  // Callback function after successful registration
    } catch (err) {
      setError('Error during registration. Please try again.');
    }
  };

  return (
    <form onSubmit={handleRegister}>
      <h2>Register</h2>
      <div>
        <label>Name</label>
        <input
          type="text"
          value={name}
          onChange={(e) => setName(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Email</label>
        <input
          type="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          required
        />
      </div>
      <div>
        <label>Password</label>
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        />
      </div>
      {error && <p className="error">{error}</p>}
      <button type="submit">Register</button>
    </form>
  );
};

export default Register;
```

### Key Props:
- `onRegisterSuccess`: A callback function triggered after a successful registration. This can be used to redirect the user to the login page or automatically log them in.
  
---

## Authentication Flow

1. **Login Flow**:
   - The user enters their email and password into the login form.
   - The login request is sent to the backend.
   - If the credentials are valid, the backend responds with an authentication token.
   - The token is stored (typically in `localStorage` or `sessionStorage`), and the user is logged in.

2. **Registration Flow**:
   - The user enters their name, email, and password into the registration form.
   - The registration request is sent to the backend.
   - If the registration is successful, the user is redirected to the login page or automatically logged in.

---

## Error Handling

Both components handle errors related to invalid inputs or failed network requests:

- **Login Errors**:
  - Invalid credentials or server error will trigger a message indicating failure to authenticate.
  
- **Registration Errors**:
  - Invalid input or failure to register will display a generic error message.

---

## Example Usage

### Login Component in a Parent Component
```jsx
import React, { useState } from 'react';
import Login from './Login';

const App = () => {
  const [isAuthenticated, setIsAuthenticated] = useState(false);

  const handleLoginSuccess = () => {
    setIsAuthenticated(true);
    // Redirect to dashboard or home page
  };

  return (
    <div>
      {!isAuthenticated ? <Login onLoginSuccess={handleLoginSuccess} /> : <h1>Welcome!</h1>}
    </div>
  );
};

export default App;
```

### Register Component in a Parent Component
```jsx
import React, { useState } from 'react';
import Register from './Register';

const App = () => {
  const [isRegistered, setIsRegistered] = useState(false);

  const handleRegisterSuccess = () => {
    setIsRegistered(true);
    // Redirect to login or directly log the user in
  };

  return (
    <div>
      {!isRegistered ? <Register onRegisterSuccess={handleRegisterSuccess} /> : <h1>Registration Successful!</h1>}
    </div>
  );
};

export default App;
```

---

## Conclusion

The **Login** and **Register** components are essential for user authentication in the application. These components handle form inputs, communicate with the backend, and manage the user's authentication state (either logging in or registering). Proper validation, error handling, and success feedback are built into the components for a smooth user experience.

```

This documentation provides an overview of both the **Login** and **Register** React components, detailing their functionality, props, error handling, and example usage. It is intended to guide developers in implementing and customizing these components for user authentication.