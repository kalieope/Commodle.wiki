# ReviewPage Component Documentation

The `ReviewPage` component retrieves and displays a list of reviews from the backend server. Each review includes the author, rating, review content, and bathroom ID.

## Table of Contents

- [Component Overview](#component-overview)
- [Dependencies](#dependencies)
- [Styles](#styles)
- [State Variables](#state-variables)
- [Component Structure](#component-structure)
- [Usage](#usage)
- [Notes](#notes)

---

### Component Overview

The `ReviewPage` component is designed to display a list of reviews fetched from a backend server. It uses the Axios library to fetch data from an API endpoint and displays each review with details such as author, rating, review content, and bathroom ID.

---

### Dependencies

The component relies on the following libraries:

- **React**: for managing component state and lifecycle with `useState` and `useEffect`.
- **Axios**: for making HTTP GET requests to retrieve review data.

---

### Styles

The component uses an inline `styles` object to apply CSS styling to various elements within the component, such as the container, review list, and review items.

---

### State Variables

- **`reviews`**: An array containing all fetched reviews, with each review represented as an object.

---

### Component Structure

```jsx
return (
  <div style={styles.container}>
    <h1>Reviews</h1>
    <div style={styles.reviewList}>
      {reviews.map((review) => (
        <div key={review.id} style={styles.reviewItem}>
          <p><strong>Author:</strong> {review.Account_email}</p>
          <p><strong>Rating:</strong> <span style={styles.reviewRating}>{'★'.repeat(review.Rating)}</span></p>
          <p><strong>Review:</strong> {review.Review_content}</p>
          <p><strong>Bathroom ID:</strong> {review.Bathroom_id}</p>
        </div>
      ))}
    </div>
  </div>
);
