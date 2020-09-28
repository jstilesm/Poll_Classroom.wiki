# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users/:id - returns the user information of displayed questions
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
* GET /api/questions/:id - returns question/poll
* POST /api/:group_id/questions - creates a question/poll relative to a group
* PATCH /api/questions/:id - edit a question/poll
* DELETE /api/questions/:id - remove a question/poll

### mult_responses
* GET /api/mult_responses/:id
* POST /api/questions/:question_id/mult_responses - create mult_response for a question, route is different such that the mult responses ties to the question it relates to 
* PATCH /api/mult_responses/:id - edit mult_response
* DELTE /api/mult_responses/:id -delete mult_response

### text_responses
* GET /api/text_responses/:id - returns text response for corresponding question
* POST /api/questions/:question_id/text_responses - creates a text response
* PATCH /api/text_responses/question_id/responses/:id - edit a text response
* DELETE /api/text_responses/:question_id/responses - delete a text response

### question_options
* GET /api/question_options/:id - returns question_option response for corresponding question
* POST /api/questions/:question_id/question_options - creates a question_option response
* PATCH /api/question_options/:id - edit a question_option response
* DELETE /api/question_options/:id - delete a question_option response

### groups
* GET /api/:user_id/groups - get all user's group
* POST /api/:user_id/groups - create group
* PATCH /api/groups/:id - update group
* DELETE /api/groups/:id - delete group

### report
* GET /api/question_reports/reports - get report
* PATCH /api/question_reports/reports/:report_id - update report
* DELETE /api/question_reports/reports/:report_id - delete report

### question_reports
* GET /api/question_reports/ - get question_report
* PATCH /api/question_reports/:question_report_id - update question_report
* DELETE /api/question_reports/:question_report_id - delete question_report


