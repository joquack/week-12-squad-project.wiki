## `users`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|username | string | not null, unique|
|email | string	| not null, indexed, unique|
|password | string | not null|
|firstName | string| not null|
|lastName | string | not null|
* index on `email, unique: true`

## `questions`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|userId | integer | not null, foreign key|
|title | text | not null|
|body | text | not null|
|createdAt | datetime | not null |
* `userId` references `users` table

## `answers`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|questionId | integer | not null, foreign key|
|body | text | not null|
|userId | integer | not null, foreign key|
|answerVotes | integer |
* `questionId` references `questions` table
* `userId` references `users` table

## `answerVotes`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|vote | boolean
|answerId | integer | not null, foreign key|
|userId | integer | not null, foreign key|
* `answerId` references `answers` table
* `userId` references `users` table