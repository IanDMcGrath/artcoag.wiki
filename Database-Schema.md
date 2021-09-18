[Home](Home)
## Users
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`avatar` | string | not null
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

## About
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`owner_id` | integer | not null, indexed, unique
`world_location` | string | 
`job_description` | text | 
`looking_for_work` | bool | not null, default false
`body` | text | 

## Arts
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key

## Comments
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key

## Blogs
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key

## WorkCriterias
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
