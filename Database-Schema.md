[Home](Home)
## Users
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | null false, indexed, unique
`email` | string | null false, indexed, unique
`avatar` | string | null false
`password_digest` | string | null false
`session_token` | string | null false, indexed, unique
`created_at` | datetime | null false
`updated_at` | datetime | null false

## About
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`owner_id` | integer | null false, indexed, unique
`world_location` | string | 
`job_description` | text | 
`looking_for_work` | bool | null false, default false
`body` | text | 

## Arts
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed
`format` | bool | null false, default false

## Comments
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key

## Blogs
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key

## WorkCriterias
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | null false, indexed, unique
