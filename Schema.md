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
| author_id | integer  | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* index on author_id

## possible_responses

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key, indexed  |
| title  | string  |  not null |
|  body | string  | not null |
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
| poll_id | integer | not null, indexed, foreign key |
| possible_responses_id | integer | not null, indexed, foreign key |
| responder_id | integer  | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* responder_id references users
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
| password_digest | string | not null | 
| session_token | string | not null, indexed, unique |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users

## unregistered visitors 

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| session_token | string | not null, indexed, unique |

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

## quizzes (bonus)

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| group_id | string | not null, indexed, foreign key |
| visitor_id | integer | not null, indexed, foreign key |
| report_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* group_id references groups
* visitor_id references visitor
