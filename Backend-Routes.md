# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users/:user_id - returns the user information of displayed questions
* POST /api/users - sign up
# PATCH /api/users/:user_id - edit user account

### session
* POST /api/session - log in
* DELETE /api/session - log out

### questions
* GET /api/questions - returns relevant questions relative to the room
* GET /api/questions/:id - returns question/poll
* POST /api/questions - creates a question/poll
* PATCH /api/questions/:id - edit a question/poll
* DELETE /api/questions/:id - remove a question/poll

### possible_responses
* POST
* PATCH
* DELTE

### responses
* GET /api/questions/:question_id/responses/:id - returns response for corresponding question
* POST /api/questions/:question_id/responses - creates a response
* PATCH /api/questions/question_id/responses/:id - edit a response
* DELETE /api/questions/:question_id/responses - delete a response

### groups
* GET
* POST
* PATCH
* DELETE

### reports
* GET
* PATCH
* DELETE


