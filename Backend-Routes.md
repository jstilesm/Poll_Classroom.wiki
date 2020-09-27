# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users/:user_id - returns the user information of displayed questions
* POST /api/users - sign up
* PATCH /api/users/:user_id - edit user account

### unregistered_visitors
* POST api/unregistered_visitor- create unregistered account
* DELETE api/unregistered_visitor/:unregistered_visitor_id - delete unregistered account

### visitors
* POST /api/users/:user_id/visitors - create participant_user
* PATCH /api/visitors/:visitors_id - edit participant_user
* DELETE /api/visitors/:visitors_id - delete participant_user 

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
* POST /api/questions/:question_id/possible_responses - create possible_response for a question, route is different such that the possible responses ties to the question it relates to 
* PATCH /api/possible_reponses/:question_id - edit possible_response
* DELTE /api/possible_responses/:question_id -delete possible_response

### text_responses
* GET /api/questions/:question_id/responses/:id - returns text response for corresponding question
* POST /api/questions/:question_id/responses - creates a text response
* PATCH /api/questions/question_id/responses/:id - edit a text response
* DELETE /api/questions/:question_id/responses - delete a text response

### mult_choice_responses
* GET /api/questions/:question_id/responses/:id - returns mult_choice response for corresponding question
* POST /api/questions/:question_id/responses - creates a mult_choice response
* PATCH /api/questions/question_id/responses/:id - edit a mult_choice response
* DELETE /api/questions/:question_id/responses - delete a mult_choice response

### question_options
* GET /api/questions/:question_id/question_options/:id - returns question_option response for corresponding question
* POST /api/questions/:question_id/question_options - creates a question_option response
* PATCH /api/questions/question_id/question_options/:id - edit a question_option response
* DELETE /api/questions/:question_id/question_options - delete a question_option response

### groups
* GET /api/groups - get all user's group
* POST /api/groups/:group_id - create group
* PATCH /api/groups/:group_id - update group
* DELETE /api/groups/:group_id - delete group

### report
* GET /api/question_reports/reports - get report
* PATCH /api/question_reports/reports/:report_id - update report
* DELETE /api/question_reports/reports/:report_id - delete report

### question_reports
* GET /api/question_reports/ - get question_report
* PATCH /api/question_reports/:question_report_id - update question_report
* DELETE /api/question_reports/:question_report_id - delete question_report


