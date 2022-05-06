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

## `tags`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|type | string | 

## `questions`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|userId | integer | not null, foreign key|
|title | text | not null|
|body | text | not null|
|createdAt | datetime | not null |
|tagId | integer | foreign key|
* `userId` references `users` table
* `tagId` references `tegs` table

## `answers`
|column name | data type | details|
|------------|-----------|--------|
|id | integer | not null, primary key|
|questionId | integer | not null, foreign key|
|body | text | not null|
|userId | integer | not null, foreign key|
|createdAt | datetime | not null |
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