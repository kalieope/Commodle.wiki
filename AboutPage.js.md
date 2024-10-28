# AboutPage Component Documentation

The `AboutPage` component is a React functional component that displays information about a group of senior computer science students working on a class project. It includes an introductory description of the team and individual profiles for each developer, including an image, name, and area of focus.

## Dependencies

- **React**: Provides the core structure for defining the component.
- **CSS File**: `AboutPage.css` for styling.
- **Assets**: Images of the team members (`colby.jpg`, `jacob.jpg`, `zach.jpg`, and `kaleigh.jpg`).

## Component Structure

The `AboutPage` component contains:

- **About Us Section**: Displays a general introduction about the project and the team.
- **Developers Section**: Lists each team member with a profile image, name, and specialization.

## Component Layout

```jsx
<div className="AboutUs">
    <h1>About Us!</h1>
    <p>We're a group of Senior computer science students at Louisiana Tech University. This website is a project for our CSC 403 - Software Engineering and Design class! We hope Commodle can one day become something truly useful!</p>

    <div className="title">
        <h2>Developers:</h2>
        <p>Here we are!</p>
    </div>

    <div className="Devs">
        <div>
            <img src={kaleigh} alt="Kaleigh Powell" />
            <h3>Kaleigh Powell</h3>
            <h6>Computer Science -- Cybersecurity</h6>
        </div>
        <div>
            <img src={colby} alt="Colby Willman" />
            <h3>Colby Willman</h3>
            <h6>Computer Science -- Cybersecurity</h6>
        </div>
        <div>
            <img src={zach} alt="Zachary Dulaney" />
            <h3>Zachary Dulaney</h3>
            <h6>Computer Science -- Game Design</h6>
        </div>
        <div className="centered-profile">
            <img src={jacob} alt="Jacob Yee" />
            <h3>Jacob Yee</h3>
            <h6>Computer Science -- Computer Engineering</h6>
        </div>
    </div>
</div>
