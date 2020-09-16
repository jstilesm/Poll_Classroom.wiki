# Postgres Database Schema
## users

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| username  | string  |  not null, indexed, unique |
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
|  id |  integer | not null, primary key  |
| title  | string  |  not null, |
|  author_id | integer  | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references users
* index on author_id

## responses

|  column name |  data type |  details |
|---|---|---|
|  id |  integer | not null, primary key  |
| body  | string  |  not null, |
| question_id | integer | not null, indexed, foreign_key |
| responder_id | integer  | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* responder_id references users
* index on responder_id
* question_id references question
* index on question_id
