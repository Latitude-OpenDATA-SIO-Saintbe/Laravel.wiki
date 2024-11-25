# React Profile Documentation

This documentation covers the **React Profile** component, which allows users to view and manage their profile information in a React application. It includes features for displaying user details, updating profile information, and handling user interactions related to their profile.

## Component Overview

The **React Profile** component is designed to display the user's profile information and provide functionality to update the profile. It can be used for personal account pages, user dashboards, or any application where users can manage their profile data.

---

## React Profile Component

The **React Profile** component fetches and displays the user's profile data, allowing them to update their details like name, email, and profile picture. It communicates with a backend API for saving the updated information and includes form validation and error handling.

### Features:
- Fetches the user's profile data from an API.
- Displays user information in an editable form.
- Allows users to update their profile details.
- Provides feedback on successful updates or errors.
- Supports handling profile picture upload.

### Code Example:

```jsx
import React, { useState, useEffect } from 'react';
import axios from 'axios';

const Profile = () => {
  const [profileData, setProfileData] = useState({
    name: '',
    email: '',
    avatar: '',
  });
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  const [isEditing, setIsEditing] = useState(false);
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    avatar: null,
  });

  // Fetch the user's profile data
  const fetchProfileData = async () => {
    try {
      const response = await axios.get('/api/profile');
      setProfileData(response.data);
      setFormData(response.data);
      setLoading(false);
    } catch (err) {
      setError('Failed to load profile data');
      setLoading(false);
    }
  };

  // Handle form input changes
  const handleInputChange = (e) => {
    const { name, value } = e.target;
    setFormData((prevState) => ({
      ...prevState,
      [name]: value,
    }));
  };

  // Handle file input (for avatar upload)
  const handleFileChange = (e) => {
    setFormData((prevState) => ({
      ...prevState,
      avatar: e.target.files[0],
    }));
  };

  // Submit updated profile data
  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const formDataToSend = new FormData();
      formDataToSend.append('name', formData.name);
      formDataToSend.append('email', formData.email);
      if (formData.avatar) {
        formDataToSend.append('avatar', formData.avatar);
      }

      await axios.put('/api/profile', formDataToSend, {
        headers: {
          'Content-Type': 'multipart/form-data',
        },
      });

      setProfileData(formData);
      setIsEditing(false);
      alert('Profile updated successfully');
    } catch (err) {
      setError('Failed to update profile');
    }
  };

  // Toggle edit mode
  const toggleEdit = () => {
    setIsEditing(!isEditing);
  };

  // Fetch profile data on mount
  useEffect(() => {
    fetchProfileData();
  }, []);

  if (loading) {
    return <p>Loading profile...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <div className="profile-container">
      <h2>User Profile</h2>
      <div className="profile-info">
        {profileData.avatar && <img src={profileData.avatar} alt="Avatar" />}
        <p>Name: {profileData.name}</p>
        <p>Email: {profileData.email}</p>
      </div>

      <button onClick={toggleEdit}>{isEditing ? 'Cancel' : 'Edit Profile'}</button>

      {isEditing && (
        <form onSubmit={handleSubmit}>
          <div>
            <label>Name:</label>
            <input
              type="text"
              name="name"
              value={formData.name}
              onChange={handleInputChange}
              required
            />
          </div>
          <div>
            <label>Email:</label>
            <input
              type="email"
              name="email"
              value={formData.email}
              onChange={handleInputChange}
              required
            />
          </div>
          <div>
            <label>Avatar:</label>
            <input
              type="file"
              name="avatar"
              onChange={handleFileChange}
              accept="image/*"
            />
          </div>
          <button type="submit">Save Changes</button>
        </form>
      )}
    </div>
  );
};

export default Profile;
```

### Key Props:
- **No external props are required for this component.** All data is fetched from the API endpoint `/api/profile`.

### State Management:
- **profileData**: Stores the fetched profile data (name, email, avatar).
- **loading**: A boolean state that indicates whether the profile data is still being loaded.
- **error**: Stores an error message if the profile data fetch or update fails.
- **isEditing**: A boolean state that toggles between view and edit mode.
- **formData**: Stores the form data for editing the profile (name, email, avatar).

---

## Features and Customization

### Profile Data Fetching:
When the component is mounted, it fetches the user's profile data from the API (`/api/profile`) and stores it in the `profileData` state. This includes basic information like the user's name, email, and avatar.

### Editable Profile Form:
If the user clicks the "Edit Profile" button, the profile switches to edit mode. In edit mode, the user can update their name, email, and avatar. The form uses controlled components, where the state is bound to the form fields (`formData` state).

### Avatar Upload:
Users can upload a new avatar image by selecting a file using the file input. This file is added to the form data and sent to the server when the form is submitted.

### Profile Update:
The form submission triggers an `axios.put()` request to update the profile. The updated data is sent to the backend in `FormData` format to support file uploads (for the avatar). Upon successful submission, the profile is updated with the new data and returned to view mode.

### Error Handling:
If any error occurs during the fetching or updating of the profile, the component will display an error message. This could be due to issues like network failures or invalid API responses.

### Success Feedback:
When the profile is successfully updated, an alert is shown to notify the user of the successful update.

### Customization:
You can customize the form to include more fields (e.g., phone number, address) by adding corresponding form fields in the `formData` and updating the backend API to handle them.

---

## Example Usage

```jsx
import React from 'react';
import Profile from './Profile';

const App = () => {
  return (
    <div>
      <h1>React Profile Example</h1>
      <Profile />
    </div>
  );
};

export default App;
```

---

## Conclusion

The **React Profile** component provides a flexible and user-friendly interface for displaying and updating a user's profile. It supports essential features like form validation, error handling, and avatar uploads. This component can be easily extended or customized for different use cases, such as adding more profile fields or integrating with additional APIs for social logins and authentication.

You can customize the styles, API endpoints, and fields according to your application's requirements.
```

This markdown documentation outlines the **React Profile** component, detailing its features, usage, state management, and how to handle profile updates, including uploading an avatar. It also includes example code for implementation.