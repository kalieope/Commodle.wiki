# Map Component Documentation

The `Map` component is a React component that displays a Mapbox map with features such as user geolocation, location markers, and a geocoding search bar. It allows users to view and select restroom locations, represented by markers, and navigate to a review page for the selected location.

## Dependencies

- **React**: For creating and managing component state and lifecycle methods.
- **ReactMapGL**: A wrapper for Mapbox in React, used to create and configure the map.
- **Axios**: Used for fetching restroom location data from an API endpoint.
- **MapboxGeocoder**: Adds a geocoding search bar for searching places on the map.
- **CSS and Image Assets**: `toilet_icon` image for markers and `index.css` for styling.

## Mapbox API Key

The Mapbox API key is stored in the constant `key` and should be kept secure. In a production environment, it is best to store it in environment variables rather than hard-coding it in the component.

## State Variables

- **viewPort**: Tracks map position, zoom level, and updates on movement.
- **selectedToilet**: Holds data for the currently selected restroom marker, used to display information in a popup.
- **userLocation**: Stores the user’s current GPS coordinates.
- **locationMarked**: Prevents the map from continually recentering on the user’s location.
- **bathrooms**: Stores data fetched from the API about restroom locations.
- **routing**: Draws a route between the user’s location and a clicked point.
- **Filters**:Enables filtering of bathroom markers based on user-selected criteria

## Functions

### `handleFavorite`
Adds or removes a bathroom from the user’s favorites list by toggling its status via API calls.

### `getRoute`
Fetches route data from userLocation to clickedLocation using the Mapbox Directions API.

### `handleChangeFilter`
Updates the filter setting and fetches bathrooms based on the selected filter (all, favorites, or preferences).

### `handleClick`
Navigates the user to the `/leavereview` page with `bathroomID` from the selected restroom.

### `handlePopupClose`
Closes the currently open popup by setting `selectedToilet` to `null`.

### `initializeGeocoder`
Initializes and attaches the MapboxGeocoder to the map, enabling place searches.

### `useEffect` Hooks

1. **Fetching Bathroom Data**:
   - Calls an API endpoint to fetch restroom location data when the component mounts, and updates `bathrooms` state.

2. **User Location**:
   - Requests user location and centers the map on it once, setting `locationMarked` to prevent continuous recentering.

## JSX Structure

The component returns a `div` that wraps `ReactMapGL` with various elements and controls:

- **Geocoder Container**:
  - A `div` with `id="geocoder-container"` placed on top of the map for the geocoding search bar.

- **Map** (`ReactMapGL`):
  - Uses `viewPort` to set initial latitude, longitude, and zoom.
  - `onMove` updates `viewPort` as the map moves.
  - Calls `initializeGeocoder` on map load.

  ### Map Controls

  - **NavigationControl**: Allows users to zoom in and out.
  - **GeolocateControl**: Centers the map on the user’s location when clicked.

  ### Markers

  - Maps over `bathrooms` to create a `Marker` for each restroom location with `toilet_icon` as the icon. Clicking a marker sets `selectedToilet` to display a popup.

  ### Popup

  - Displays information about the selected restroom location with an option to navigate to the review page.

## CSS Classes and Inline Styles

The component uses CSS classes and inline styling:

- **Geocoder Container**: Styles to position the search bar overlay on the map.
- **Marker Icon**: `toilet_icon` image styled with dimensions and cursor pointer to indicate interactivity.
- **Popup**: Contains a title and button for navigation to the review page.

## Usage

To use the `Map` component, ensure that you have:

1. Set up Mapbox with the required API key.
2. Installed the necessary dependencies.
3. Imported `Map` and included it in your component or routing structure.

Example usage:

```jsx
import Map from './components/Map';

function App() {
  return <Map />;
}

export default App;
