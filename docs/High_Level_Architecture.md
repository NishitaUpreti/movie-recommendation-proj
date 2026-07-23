# High Level Architecture

## Overview

The Movie Recommendation System follows a microservice-based architecture consisting of four major components:

- React Frontend
- Node.js + Express Backend
- MongoDB Database
- Python FastAPI ML Service

Each component is responsible for a specific part of the application, making the system modular and easier to maintain.

---

## System Architecture

```
                    User
                      |
                      v
              React Frontend
                      |
                      v
            Node.js + Express API
                      |
              --------------------
              |                  |
              v                  v
          MongoDB            FastAPI
                                  |
                                  v
                        Recommendation Engine
                                  |
                                  v
                            Movie Dataset/API
```

---

## Responsibilities

### React Frontend

Responsible for:
- User Interface
- Movie search and filtering
- Displaying recommendations
- Watchlist management
- Reviews and ratings
- Communicating with the Express backend

---

### Node.js + Express

Responsible for:
- Business logic
- Authentication
- User management
- Movie-related APIs
- Managing reviews and ratings
- Communicating with MongoDB
- Communicating with the ML service

---

### MongoDB

Responsible for storing:
- User information
- Watchlists
- Watched movies
- Reviews
- Ratings
- Cached recommendations

---

### FastAPI (ML Service)

Responsible for:
- Running recommendation algorithms
- Processing user preferences
- Generating movie recommendations
- Communicating with the movie dataset/API when required

---

## Recommendation Pipeline

The recommendation system follows the pipeline below:

1. User watches or rates movies.
2. The system identifies user preferences.
3. Similar movies are identified.
4. Already watched movies are removed.
5. Movies are filtered based on subscribed streaming platforms.
6. Results are ranked using popularity and ratings.
7. Recommendations are stored and sent to the frontend.

---

## Major Modules

- Authentication
- User Profile
- Movies
- Search & Filters
- Recommendations
- User Movie Library
- Reviews & Ratings

---

## User Movie Library

Contains:
- Watchlist
- Watched Movies
- Favorites (optional)

---

## Recommendation Factors

Recommendations are generated using:

- User's watched movies
- User ratings
- Similar movies
- Inferred genre preferences
- Streaming platform preferences
- Popularity and movie ratings

---

## Technology Stack

| Component       | Technology          |
|-----------------|---------------------|
| Frontend        | React + Vite        |
| Backend         | Node.js + Express   |
| Database        | MongoDB             |
| ML Service      | Python + FastAPI    |
| ML Library      | Scikit-learn        |
| Version Control | Git + GitHub        |

---

## Development Philosophy

- Build only what is required for the current sprint.
- Avoid unnecessary data storage.
- Learn technologies when they are needed.
- Keep services modular and independent.
- Prioritize the recommendation system over auxiliary features.
