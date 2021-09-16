[Home](Home)
## Users
column name | type | constraints
----------- | ---- | -----------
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
Column name | type | constraints
----------- | ---- | -----------
id | integer | not null, primary key

## Comments
Column name | type | contraints
----------- | ---- | ----------
id | integer | not null, primary key

## Blogs
Column name | type | contraints
----------- | ---- | ----------
id | integer | not null, primary key

## WorkCriterias
Column name | type | contraints
----------- | ---- | ----------
id | integer | not null, primary key
username | string | not null, indexed, unique
