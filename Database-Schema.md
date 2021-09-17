[Home](Home)
## Users
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
business | boolean | not null
lfwork | boolean | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

## Arts
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key

## Comments
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key

## Blogs
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key

## WorkCriterias
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
username | string | not null, indexed, unique
