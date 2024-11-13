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
    Account_email = Column(String, primary_key=True, index=True)
    Gender_Preference = Column(String, index=True)
    Type_Preference = Column(String, index=True)
    Accessibility_Preference = Column(String, index=True)
    Floor_Preference = Column(String, index=True)
    Stall_Preference = Column(String, index=True)
    Changing_Table_Preference = Column(String, index=True)
```
- Location
  - The Location model holds information about various locations.
```python
class Location(Base):
    __tablename__ = "Location_information"
    location_identity = Column(String, primary_key=True, index=True)
    lat_val = Column(String, index=True)
    long_val = Column(String, unique=True, index=True)
    loc_name = Column(String, index=True)
    Bathroom_rating = Column(String, index=True)
    Bathroom_desc = Column(String, index=True)
    Gender_Preference = Column(String, index=True)
    Type_Preference = Column(String, index=True)
    Accessibility_Preference = Column(String, index=True)
    Floor_Preference = Column(String, index=True)
    Stall_Preference = Column(String, index=True)
    Changing_Table_Preference = Column(String, index=True)
```
- Favorites
 - The Favorites model stores a user's favorites.
```python
class Favorites(Base):
    __tablename__="UserFavorites"
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    user_email = Column(String, index=True, nullable = False)
    bathroom_keyval = Column(String, index=True, nullable = False)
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
-FavoriteCreate
 - The FavoriteCreate model is used to add a favorite to the database.
```python
class FavoriteCreate(BaseModel):
    user_email: str
    bathroom_keyval: str
```
-PrefCreate
 - The PrefCreate model is used to create a user with their preferences.
```python
class PrefCreate(BaseModel):
    Account_email: str
    Gender_Preference: str
    Type_Preference: str
    Accessibility_Preference: str
    Floor_Preference: str
    Stall_Preference: str
    Changing_Table_Preference: str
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
```python
@app.post("/reviews/")
def submit_review(review: ReviewCreate):
    db = SessionLocal()
    db_review = Review(Account_email=review.Account_email, Rating=review.Rating, Review_content=review.Review_content, Bathroom_id=review.Bathroom_id)
    db.add(db_review)
    db.commit()
    db.refresh(db_review)
    db.close()
    return db_review

@app.post("/users/")
def create_preference(pref: PrefCreate):
    db = SessionLocal()
    db_user = User(Account_email=pref.Account_email, Gender_Preference=pref.Gender_Preference, Type_Preference=pref.Type_Preference,
                   Accessibility_Preference=pref.Accessibility_Preference, Floor_Preference=pref.Floor_Preference,
                   Stall_Preference=pref.Stall_Preference, Changing_Table_Preference=pref.Changing_Table_Preference)
    db.add(db_user)
    db.commit()
    db.refresh(db_user)
    return db_user

@app.post("/favorites/")
def create_favorite(favorite: FavoriteCreate, db: Session = Depends(get_db)):
    db_favorite = Favorites(user_email=favorite.user_email, bathroom_keyval=favorite.bathroom_keyval)
    db.add(db_favorite)
    db.commit()
    db.refresh(db_favorite)
    return db_favorite
 
@app.get("/favorites/")
def check_favorites(user_email: str = Query(...), bathroom_keyval: str = Query(...), db: Session = Depends(get_db)):
    favorite = db.query(Favorites).filter(
        Favorites.user_email == user_email,
        Favorites.bathroom_keyval == bathroom_keyval
    ).first()
    #run if the account has the bathroom as a favorite
    if favorite:
        return True
    #the user is not favorited
    else:
        return False

@app.delete("/favorites/")
def delete_favorite(user_email: str, bathroom_keyval: str, db: Session = Depends(get_db)):
    favorite = db.query(Favorites).filter(
        Favorites.user_email == user_email,
        Favorites.bathroom_keyval == bathroom_keyval
    ).first()
    db.delete(favorite)
    db.commit()
    return {"Favorite removed successfully"}
 
@app.get("/locations/")
def get_all_locations(db: Session = Depends(get_db)):
    locations = db.query(location).all()
    return[
        {
            "location_identity": location.location_identity,
            "lat_val": location.lat_val,
            "long_val": location.long_val,
            "loc_name": location.loc_name,
            "Bathroom_rating": location.Bathroom_rating,
            "Bathroom_desc": location.Bathroom_desc
        }
        for location in locations
    ]

@app.get("/reviews/")
def get_all_reviews(db: Session = Depends(get_db)):
    reviews = db.query(Review).all()
    return[
        {
            "id": review.id,
            "Account_email": review.Account_email,
            "Rating": review.Rating,
            "Review_content": review.Review_content,
            "Bathroom_id": review.Bathroom_id
        }
        for review in reviews
    ]

@app.get("/reviews/user/")
def get_your_reviews(Account_email: str, db: Session = Depends(get_db)):
    rev = db.query(Review).filter(Review.Account_email == Account_email).all()
    return[
        {
            "Account_email": review.Account_email,
            "Rating": review.Rating,
            "Review_content": review.Review_content,
            "Bathroom_id": review.Bathroom_id
        }
        for review in rev
    ]

@app.get("/users/yourpref/")
def get_your_preferences(Account_email: str, db: Session = Depends(get_db)):
    pref = db.query(User).filter(User.Account_email == Account_email).all()
    return[
        {
            "Gender_Preference": User.Gender_Preference,
            "Type_Preference": User.Type_Preference,
            "Accessibility_Preference": User.Accessibility_Preference,
            "Floor_Preference": User.Floor_Preference,
            "Stall_Preference": User.Stall_Preference,
            "Changing_Table_Preference": User.Changing_Table_Preference
        }
        for User in pref
    ]

@app.get("/UserFavorites/")
def get_your_favorites(user_email: str, db: Session = Depends(get_db)):
    favs = db.query(location).join(Favorites, location.location_identity == Favorites.bathroom_keyval).filter(Favorites.user_email == user_email).all()
    return[
        {
            "lat_val": location.lat_val,
            "long_val": location.long_val,
            "loc_name": location.loc_name,
            "Bathroom_rating": location.Bathroom_rating,
            "Bathroom_desc": location.Bathroom_desc,
            "location_identity": location.location_identity
        }
        for location in favs
    ]

@app.get("/users/preferences/")
def get_matching_locations(user_email: str, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.Account_email == user_email).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")

    matching_locations = db.query(location).filter(
        location.Gender_Preference == user.Gender_Preference,
        location.Type_Preference == user.Type_Preference,
        location.Accessibility_Preference == user.Accessibility_Preference,
        location.Floor_Preference == user.Floor_Preference,
        location.Stall_Preference == user.Stall_Preference,
        location.Changing_Table_Preference == user.Changing_Table_Preference
    ).all()
    return[
        {
            "lat_val": loc.lat_val,
            "long_val": loc.long_val,
            "loc_name": loc.loc_name,
            "Bathroom_rating": loc.Bathroom_rating,
            "Bathroom_desc": loc.Bathroom_desc,
            "location_identity": loc.location_identity
        }
        for loc in matching_locations
    ]
```
## Running the Application
To run the FastAPI application, use the following command:
```bash
uvicorn main:app --reload
```