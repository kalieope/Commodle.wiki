# Overview
 - The AccountPage component represents a user’s account profile page in a web application built with React and Firebase Authentication. This page allows users to update preferences, view their favorites, reviews, and update their password.

# Key Features:
### User Preferences: The user can set and update various preferences such as gender, type, accessibility, floor, stall, and changing table.
### Favorites: Displays a list of the user's favorite bathroom locations, including their names, ratings, and descriptions.
### Reviews: Displays a list of reviews submitted by the user, including the review content and ratings.
### Password Change: Allows users to change their account password.
### Logout: Provides the functionality to log out of the account.

# Dependencies
 - This component uses the following dependencies:

  - React: JavaScript library for building user interfaces.
  - Firebase: Firebase Authentication and Firestore services for user authentication.
  - Axios: Promise-based HTTP client for making requests to the backend server.

# Component Breakdown
## State Variables
 - newPassword: Stores the new password entered by the user when they wish to change it.
 - genderPreference, typePreference, accessPreference, floorPreference, stallPreference, tablePreference: Stores the selected preferences by the user.
 - favorites: Stores a list of the user's favorite bathrooms.
 - reviews: Stores a list of reviews left by the user.
 - allPrefs: Stores all preferences currently set for the user.
## Firebase Authentication
 - The component makes use of Firebase Authentication for user login and logout functionality. The getAuth function is used to get the current authenticated user.

## API Requests (via Axios)
 - POST /users/: Updates the user's preferences.
 - GET /UserFavorites/: Fetches the list of favorite bathroom locations for the authenticated user.
 - GET /reviews/user/: Fetches the reviews left by the authenticated user.
 - GET /users/yourpref/: Fetches the current preferences for the user.
## Helper Functions
 - checkuser(): Verifies if the user is logged in. If the user is not authenticated, an error message is logged, and the function returns false.

 - handlePrefChange(): Sends a POST request to the server with the current preferences (gender, type, access, floor, stall, table) to update the user's preferences in the database.

 - handleLogout(): Signs the user out using Firebase’s signOut() method and redirects them to the login page.

 - handleChangePassword(): Uses Firebase’s updatePassword() method to update the user's password, and logs them out afterward.

## Effects (useEffect)
 - Fetching Favorites: Fetches the user's favorite locations using a GET request to the /UserFavorites/ API endpoint.

 - Fetching Reviews: Fetches the user's reviews using a GET request to the /reviews/user/ API endpoint.

 - Fetching Preferences: Fetches the user's current preferences from the /users/yourpref/ API endpoint.

## JS Layout
 - The AccountPage component renders the following UI elements:

 - Profile Header:
 -- Displays the user's email as a welcome message.
 - Logout Button:
 -- Allows the user to log out of the account.
 - Preferences Section:
 -- Displays dropdown menus for each user preference (gender, type, access, floor, stall, and changing table).
 -- A "Set Preferences" button submits the selected preferences to the backend.
 - Favorites Section:
 -- Displays a list of the user's favorite bathroom locations with details like name, rating, description, latitude, and longitude.
 - Reviews Section:
 -- Displays a list of reviews submitted by the user, showing the author's email, rating, review content, and associated bathroom ID.
 - Current Preferences Section:
 -- Displays the current preferences stored for the user (gender, type, access, floor, stall, and changing table).
 - Change Password Section:
 -- Allows the user to input a new password to update their account password.
 -- A "Change Password" button submits the new password to Firebase Authentication.
 
## Styling
- The component uses inline styles for quick, scoped styling. Below are some key styling elements:

 -- headerStyle: Styles the profile header with centered text, large font size, and padding.
 -- buttonStyleL and buttonStyle: Style the logout and submit buttons with colors and padding.
 -- inputp: Styles the password input field.
 -- preferencesStyle: Styles the preferences section with padding, background color, and shadow.
 -- favsStyle and reviewsStyle: Styles the favorites and reviews sections with scrollable containers, padding, and shadow.
 -- allprefStyle: Styles the section showing the current preferences of the user.
# Usage
 ## To use the AccountPage component:

 - Ensure Firebase is initialized and user authentication is properly set up.

## Install required dependencies:

```bash
npm install firebase axios react-router-dom
```

## Place the AccountPage component within a route, such as:

```javascript
<Route path="/account" element={<AccountPage />} />
```
Make sure your backend server is running on the appropriate URL (http://localhost:8000) for the API endpoints.