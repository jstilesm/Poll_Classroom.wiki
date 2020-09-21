 
### FrontEnd Routes:
####  This App will start as a basic room where a head user can ask questions/take attendance to those in the room. The head of the room is privately provided this information from those who participate in the room. 

* Root
    * /CreatorApp
       * NavBar
       * Poll/Question Component
       * Footer
    * /ViewerApp
       * ViewerHeader
       * Poll/Question Component
 

### CreatorApp:
* / 
   * SplashPage
* /login
   * loginForm
* /signup
   * signupForm
* /account
   * edit user account
        
* /questions
   * QuestionToolbar
      * Toolbar that provides filtering of questions
   * QuestionContainer
      * GroupContainer
        * Group container will group all the questions within the QuestionContainer

* /create
  * Create QuestionContainer
     * MultipleChoiceForm
     * FreeResponse Form

* /users/:userId
   * ProfileComponent
   * PollIndex
      * PollIndexItem

* /reports
  * ReportsToolbar
  * ReportsContainer


### ViewerApp:
* / 
 * JoinQuestionForm

* /question-url
   * GetRandomScreenname 
   * PollResponseContainer
     * PollResponseOptions

 


 

