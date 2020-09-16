 
### FrontEnd Preface:
####  This App will start as a basic room where a head user can ask questions/take attendance to those in the room. The head of the room is privately provided this information from those who participate in the room. 

* Root
    * App
       * NavBar
       * Poll/Question Component
       * Footer
The following routes, defined in App, will render components between NavBar and Footer.

 
### These Routes parts will be vital for Auth:
* /login
   * SessionForm
* /signup
   * SessionForm

### Main Routes

* /poll
   * PollIndex
      * An index of all questions to be provided to the "visiting" users
* /users/:userId
   * ProfileComponent
   * PollIndex
      * PollIndexItem
          

* An exclusive page where the "main user" can access all his own questions and linked responses that correspond to their profile

### Question Routes
* /questions/new
   * QuestionForm
       * Form for creating a new poll/question (maybe need one route for each?)
* /questions/:questionId
   * QuestionShow
      * Route to show a question 

* /questions/:questionId/edit
   * QuestionForm
      * Form to edit a question

### Response Routes

* /responses/new
   * ResponseForm
      * Form to response to a given question
* /responses/:responseId/edit
   * ResponseForm
      * Form to edit a response
 

