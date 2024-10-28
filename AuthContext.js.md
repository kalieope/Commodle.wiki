# AuthContext Documentation

The `AuthContext` module provides a context-based authentication mechanism for managing user authentication state in a React application. It enables components to access and modify the authentication state easily.

## Overview

The `AuthContext` consists of a context provider (`AuthProvider`) and a custom hook (`useAuth`) that simplifies the process of accessing the authentication state and methods throughout the application.

## Table of Contents

- [Dependencies](#dependencies)
- [Component Structure](#component-structure)
- [Usage](#usage)

## Dependencies

This module relies on the following libraries:

- `react`: The core library for building user interfaces.

## Component Structure

### AuthContext Creation

The context is created using `createContext` from React, providing a way to share authentication state across the component tree without passing props manually at every level.

```javascript
const AuthContext = createContext();
```
### AuthProvider
The AuthProvider component is responsible for providing the authentication state and methods to its children.

#### State Management
It maintains the following state:
 - isAuthenticated: A boolean indicating whether the user is currently authenticated.
```javascript
const [isAuthenticated, setIsAuthenticated] = useState(false);
```
#### Authentication Methods
Two methods are provided to manage the authentication state:
 - login: Sets isAuthenticated to true.
 - logout: Sets isAuthenticated to false.
```javascript
const login = () => setIsAuthenticated(true);
const logout = () => setIsAuthenticated(false);
```
#### Rendering
The AuthProvider wraps its children with AuthContext.Provider, passing the authentication state and methods as the context value.
```javascript
return (
  <AuthContext.Provider value={{ isAuthenticated, login, logout }}>
    {children}
  </AuthContext.Provider>
);
```
### useAuth Hook
The useAuth hook allows components to easily access the authentication context. It utilizes useContext to provide the context value.
```javascript
export const useAuth = () => useContext(AuthContext);
```
## Usage
To use the AuthProvider and the useAuth hook, follow these steps:
 1. Wrap your application with AuthProvider to provide the authentication context:
```javascript
import { AuthProvider } from './AuthContext';

const App = () => (
  <AuthProvider>
    {/* Your application components */}
  </AuthProvider>
);
```
2. Access authentication state and methods in your components using the useAuth hook:
```javascript
import { useAuth } from './AuthContext';

const MyComponent = () => {
  const { isAuthenticated, login, logout } = useAuth();

  return (
    <div>
      {isAuthenticated ? (
        <button onClick={logout}>Logout</button>
      ) : (
        <button onClick={login}>Login</button>
      )}
    </div>
  );
};
```
