# Postgres Database Schema

## users

|  column name |  data type |  details |
|---|---|---|
|   id |  integer | not null, primary key  |
| username  | string  |  not null, indexed, unique |
| first_name | string | not null |
| last_name | string | not null |
|  email | string  | not null, indexed, unique  |
| password_digest | string | not null | 
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## questions

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key, indexed  |
| title  | string  |  not null |
| type | string | not null |
| closed | boolean | not null |
| response_limit| integer| not null default 1|
| allow_unregistered | boolean | not null |
| group_id | integer | not null, indexed, foreign key |
| author_id | integer  | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* group_id references groups
* index on author_id
* type: single answer, multiple answers, text response, true/false


## possible_responses

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key, indexed  |
|  title | string  | not null |
| correct | boolean | not null, default false | 
| question_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* question_id references questions
* index on possible_responses_id


## responses

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| body  | string  |  not null, |
| question_id | integer | not null, indexed, foreign key |
| visitor_id | integer  | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* visitor_id references visitors
* index on responder_id
* question_id references question
* index on question_id

## groups

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| name  | string  |  not null, |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on groups_id
* user_id references users

## visitors 

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| visitor_username  | string  |  not null |
| visitor_type_id | integer | not null, indexed, foreign key |
| visitor_type| string | not null indexed |
| password_digest | string | not null | 
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* visitor_type_id joins visitors table with unregistered visitors table, and gives a randomly generated username.


## unregistered visitors 

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

 * allows user without username/password to respond to a question

## reports (bonus)

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| response_id | integer | not null, indexed, foreign key |
| question_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* response_id references responses
* question_id references questions

## question_reports (bonus)

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| question_id | integer | not null, indexed, foreign key |
| report_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* report_id references reports
* question_id references questions





## Quizzes

* Feels redundant to reports for now, will think on another bonus that excites me
