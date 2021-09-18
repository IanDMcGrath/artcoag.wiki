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

## Abouts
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
`title` | string | null false, indexed
`description` | text | 
`url` | string | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false

## Portfolios
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false
`owner_id` | integer | null false, indexed
`artwork_id` | integer | null false, indexed
* join table

## Comments
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`commenter_id` | integer | null false, indexed
`post_id` | integer | null false, indexed
`created_at` | datetime | null false
`updated_at` | datetime | null false

## ArtLikes
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`liker_id` | integer | null false, indexed
`art_id` | integer | null false, indexed
* join table

## BlogLikes
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`liker_id` | integer | null false, indexed
`blog_id` | integer | null false, indexed
* join table

## Rating
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`rater_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
`rating` | integer | null false

## Review
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`reviewer_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
`body` | text | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false

## Blogs
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed
`title` | string | null false, indexed
`category` | string | null false
`body` | text | 
`created_at` | datetime | null false
`updated_at` | datetime | null false

## Carts
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed

## Items
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`vendor_id` | integer | null false, indexed
`amount` | integer | null false, indexed
`category` | string | null false
`title` | string | null false, indexed, unique true
`description` | text | null false 
`created_at` | datetime | null false
`updated_at` | datetime | null false

## CartItems
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`cart_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
* join table

## Magazines
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed
`body` | text | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false

## Softwares
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`name` | string | null false
`url` | string | null false
`icon_img_url` | string | null false


