# React Review Component Documentation

This documentation explains the purpose and functionality of each part of the `Review` component. The component is designed to allow users to submit and view reviews, with styling provided inline.

## Table of Contents
- [Overview](#overview)
- [Dependencies](#dependencies)
- [Component Styles](#component-styles)
- [Helper Functions](#helper-functions)
- [Usage](#usage)

---

## Overview

The `Review` component is a React component that:
1. Retrieves and displays existing reviews.
2. Allows authenticated users to submit a new review, which includes a rating and review text.
3. Uses Firebase for authentication and Axios for HTTP requests.

## Dependencies

1. **React Router**:
   - `useNavigate`: To navigate between routes.
   - `useLocation`: To access state data passed from another component.
2. **Firebase Authentication**: Authenticates the user.
3. **Axios**: Handles the HTTP POST request to submit a review.

## Component Styles

An object named `styles` contains inline CSS for various elements of the component. This approach provides a modular and organized styling format for components.

### Styles Breakdown
- `container`: Style for the main container, including background color, padding, and border.
- `header`: Styling for the header.
- `reviewList`, `reviewItem`, `reviewRating`: Styles for displaying the review list and items.
- `form`, `formLabel`, `formInput`, `formTextarea`, `formButton`: Styles for the form fields and button.

## Helper Functions

### User Authentication Check
- **Purpose**: Checks if the current user is authenticated using Firebase.
- **Returns**: Boolean (`true` if authenticated, `false` otherwise).

```javascript
function checkuser() {
  if (!auth.currentUser) {
    console.error("No authenticated user");
    return false;
  } else {
    return true;
  }
}
```
### Review Submission
The **handleSubmit** function is triggered when the user submits the review form. It performs the following actions:
1. Prevents the default form submission behavior.
2. Checks if the user is authenticated.
3. Sends a POST request to the backend API with the review details.
4. Navigates back to the reviews page upon successful submission.
```javascript
const handleSubmit = async (e) => {
  e.preventDefault();
  // Additional code to handle submission
};
```
## Usage
To use the **Review** component, ensure that:
 1. Firebase authentication is properly set up.
 2. The backend API is accessible at the specified endpoint for submitting reviews.

Example of including the **Review** component:
```javascript
import Review from './Review';

const App = () => (
  <div>
    <Review />
  </div>
);
```
