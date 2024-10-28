# `Login` Component Documentation

The `Login` component provides a user interface for logging in to an application using Firebase Authentication. It includes email and password input fields, along with navigation links for switching to a sign-up view.

## Dependencies

This component uses several imports:

- **React and React Hooks**: `useState` is used to manage component state.
- **Firebase Authentication**: `signInWithEmailAndPassword` for handling user login.
- **Routing**: `useNavigate` from `react-router-dom` for navigation to different pages.
- **Context**: `useAuth` from `AuthContext` provides the `login` function.
- **Icons**: `email_icon` and `password_icon` are used for visual aids in the email and password input fields.

## Props

The `Login` component does not take any props. It relies on internal state and context.

## State Variables

The component maintains three pieces of state:

- **`action`**: Tracks the current form action ("Login" or "Sign Up").
- **`email`**: Holds the user's email address.
- **`password`**: Holds the user's password.

## Functions

### `handleClick()`

- **Purpose**: Navigates the user to the sign-up page.
- **Usage**: Called when the user clicks on the "Sign Up" button.

### `handleSubmit(e)`

- **Purpose**: Authenticates the user with Firebase using email and password.
- **Parameters**: `e` - The event object from the form submission.
- **Usage**: Called when the user clicks the "Submit" button. It prevents the default form submission, signs in the user, updates the login state, and navigates to the homepage.

### `setEmail(e)`, `setPassword(e)`

- **Purpose**: Updates the `email` and `password` state variables as the user types.
- **Usage**: Bound to the `onChange` event of the email and password input fields.

## Layout and Structure

### Container Elements

- **`container`**: The main wrapper for the entire component.
- **`header`**: Contains the action text (e.g., "Login") and an underline for styling.
- **`inputs`**: Wrapper for the email and password input fields.
- **`submit-container`**: Contains the "Sign Up" and "Login" buttons to switch between actions.
- **`take-input`**: Contains the "Submit" button for form submission.

### Input Fields

Each input field is contained in a `div` with the `input` class:

- **Email Input**: Displays an email icon (`email_icon`) and allows users to enter their email address.
- **Password Input**: Displays a password icon (`password_icon`) and allows users to enter their password.

### Conditional Elements

- **Forgot Password**: Only displayed when the action is "Login" (`action === "Login"`).
- **Action Switch Buttons**: "Sign Up" and "Login" buttons allow users to toggle between login and sign-up actions.

## Classes

Several CSS classes are used for styling:

- **`container`**: Styles the main container.
- **`header`, `text`, `underline`**: Styles for the header section.
- **`inputs`, `input`**: Styles for the input fields.
- **`submit-container`**: Styles for the container holding the "Sign Up" and "Login" buttons.
- **`take-input`, `turn`**: Styles for the submit button.
- **`gray`**: Applied conditionally to disable an action (e.g., show inactive state).

## Example Usage

To render the `Login` component, import and include it in the main application or route configuration:

```jsx
import Login from './components/Login';

function App() {
    return (
        <div>
            <Login />
        </div>
    );
}

export default App;
