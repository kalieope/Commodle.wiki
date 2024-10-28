# Signup Component Documentation

The `Signup` component is a React functional component that provides a UI for user registration (sign up) with Firebase Authentication. This component utilizes Firebase’s `createUserWithEmailAndPassword` function to register users and navigate to the login page upon successful registration. It also includes a UI with email and password input fields, sign-up, and login buttons, and a submit button for form submission.

## Dependencies

- **React**: Provides core functionality for creating components, managing state, and navigation.
- **axios**: Although imported, it is not currently used in the component. It can be removed or used for API calls if needed.
- **Firebase**: The Firebase Authentication function `createUserWithEmailAndPassword` is used for signing up users.
- **CSS File**: `LoginSignup.css` for styling the component.
- **Assets**: `email_icon` and `password_icon` for icons representing the email and password fields.

## Props and State

This component does not receive any props, but it manages its internal state:

- **action** (String): Manages the current action text, defaulting to `"Sign Up"`.
- **email** (String): Stores the user's email input.
- **password** (String): Stores the user's password input.

## Functions

### `handleClick`
- Navigates the user to the `/login` route, presumably for an existing login component or view.
  
### `handleSubmit`
- **Parameter**: `e` (Event): Prevents the default form submission behavior.
- **Functionality**: Attempts to sign up a user with the given email and password using Firebase’s `createUserWithEmailAndPassword`.
- **Error Handling**: Logs any errors that occur during the sign-up process.
- **Navigation**: Redirects the user to `/login` after successful registration.

## Component Structure

```jsx
<div className="container">
    <div className="header">
        <div className="text">{action}</div>
        <div className="underline"></div>
    </div>

    <div className="inputs">
        <div className="input">
            <img src={email_icon} alt="" />
            <input 
                type="email" 
                placeholder="Email Address"
                value={email}
                onChange={(e) => setEmail(e.target.value)} 
            />           
        </div>
        <div className="input">
            <img src={password_icon} alt="" />
            <input 
                type="password" 
                placeholder="Password"
                value={password}
                onChange={(e) => setPassword(e.target.value)} 
            />           
        </div>
    </div>
    
    <div className="submit-container">
        <div className={action === "Login" ? "submit gray" : "submit"} onClick={() => { setAction("Sign Up") }}>Sign Up</div>
        <div className={action === "Sign Up" ? "submit gray" : "submit"} onClick={handleClick}>Login</div>
    </div>
    
    <div className="take-input">
        <div className={action === "Submit" ? "turn gray" : "turn"} onClick={handleSubmit}>Submit</div>
    </div>
</div>
