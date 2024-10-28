# FastAPI Application Documentation

This documentation provides an overview of a FastAPI application that connects to a MySQL database, handles user accounts, locations, and reviews.

## Overview

The application is built with FastAPI and uses SQLAlchemy for database interactions. It supports CORS for cross-origin requests, allowing communication with a React frontend.

## Dependencies

The following libraries are used in this application:

- `fastapi`: The main framework for building the API.
- `uvicorn`: ASGI server for running the application.
- `sqlalchemy`: ORM for database interactions.
- `pydantic`: For data validation and serialization.

## Database Configuration

### DATABASE_URL

Set the `DATABASE_URL` variable to your MySQL database connection string.

```python
DATABASE_URL = "{DB_URL}"  # Replace with actual database URL
```

## Middleware
- CORS Middleware
  - CORS (Cross-Origin Resource Sharing) is configured to allow requests from the specified origin.
```python
origins = ["http://localhost:3000"]  # React frontend
```
- Middleware Setup
  - CORS middleware is added to the FastAPI app.
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```
## Database Models
- User
  - The User model represents the user account information.
```python
class User(Base):
    __tablename__ = "Account_Info"
    Account_name = Column(String, primary_key=True, index=True)
    Account_email = Column(String, index=True)
    Account_pass = Column(String, unique=True, index=True)
```
- Location
  - The Location model holds information about various locations.
```python
class Location(Base):
    __tablename__ = "Location_information"
    location_identity = Column(String, primary_key=True, index=True)
    lat_val = Column(String, index=True)
    long_val = Column(String, unique=True, index=True)
```
- Review
  - The Review model stores reviews associated with users.
```python
class Review(Base):
    __tablename__ = "reviews"
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    Account_email = Column(String, index=True)
    Rating = Column(Integer, index=True)
    Review_content = Column(String, index=True)
    Bathroom_id = Column(Integer, index=True)
```
- Database Initialization
  - All database tables are created at the startup of the application:
```python
Base.metadata.create_all(bind=engine)
```

## Pydantic Models
- UserCreate
  - The UserCreate model is used for creating new user accounts.
```python
class UserCreate(BaseModel):
    name: str
    email: str
    password: str
```
- ReviewCreate
  - The ReviewCreate model is used for submitting reviews.
```python
class ReviewCreate(BaseModel):
    Account_email: str
    Rating: int
    Review_content: str
    Bathroom_id: int
```

## API Endpoints
- Submit a Review
  - POST /reviews/
  - Submits a new review.
  Request Body
```json
{
    "Account_email": "user@example.com",
    "Rating": 5,
    "Review_content": "Great experience!",
    "Bathroom_id": 1
}
```
- Get All Locations
  - GET /locations/
  - Retrieves all location records from the database
```json
[
    {
        "location_identity": "location1",
        "lat_val": "34.0522",
        "long_val": "-118.2437"
    },
    ...
]
```
- Get All Reviews
  - GET /reviews/
  - Retrieves all reviews from the database.
```json
[
    {
        "id": 1,
        "Account_email": "user@example.com",
        "Rating": 5,
        "Review_content": "Great experience!",
        "Bathroom_id": 1
    },
    ...
]
```
## Running the Application
To run the FastAPI application, use the following command:
```bash
uvicorn main:app --reload
```