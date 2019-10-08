# Back End Routes

## HTML 
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of created quizzes
* POST /api/users - sign up

### session 
* POST /api/session - login 
* DELETE /api/session - log out

### quizzes
* GET /api/quizzes - returns relevant quizzes (filtered by data/params
* GET /api/quizzes/:id - returns quiz
* POST /api/quizzes - creates a quiz
* PATCH /api/quizzes/:id - edit a quiz
* DELETE /api/quizzes/:id - remove a quiz

