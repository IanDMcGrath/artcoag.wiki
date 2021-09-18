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
* has one about
* has one portfolio
* has many arts through portfolio
* has many comments
* has many magazines
* has many assets
* has one cart
* has many items through cart
* has many ratings
* has many reviews
* has many asset_ratings through assets
* has many asset_reviews through assets
* has many likers
* has many liked_blogs
* has many liked_arts
* has many follows
* has many followers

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
`artist_id` | integer | null false, indexed
`format` | bool | null false, default false
`title` | string | null false, indexed
`description` | text | 
`url` | string | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false
* belongs to artist
* has many likes
* has many comments
* has many art_softwares

## Comments
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`commenter_id` | integer | null false, indexed
`post_id` | integer | null false, indexed
`parent_id` | integer | indexed
`created_at` | datetime | null false
`updated_at` | datetime | null false
* belongs to commenter
* belongs to parent_comment
* has many comments
* has many likes

## Follows
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`follower_id` | integer | null false, indexed
`followee_id` | integer | null false, indexed
* join table
* belongs to follower
* belongs to followee

## ArtLikes
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`liker_id` | integer | null false, indexed
`art_id` | integer | null false, indexed
* join table
* belongs to liker
* belongs to art

~~## BlogLikes
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`liker_id` | integer | null false, indexed
`blog_id` | integer | null false, indexed
* join table
* belongs to liker
* belongs to blog~~

## ReviewLikes
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`liker_id` | integer | null false, indexed
`review_id` | integer | null false, indexed
* join table
* belongs to liker
* belongs to review

## Rating
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`rater_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
`rating` | integer | null false
* belongs to rater
* belongs to item

## Review
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`reviewer_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
`body` | text | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false
* belongs to reviewer
* belongs to item
* has many likes
* has many comments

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
* belongs to owner
* has many likes
* has many comments

## Carts
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed
* belongs to owner
* has many items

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
* belongs to vendor
* belongs to cart

## CartItems
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`cart_id` | integer | null false, indexed
`item_id` | integer | null false, indexed
* join table
* belongs to cart
* has many items

## Magazines
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`owner_id` | integer | null false, indexed
`body` | text | null false
`created_at` | datetime | null false
`updated_at` | datetime | null false
* belongs to owner

## Softwares
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`name` | string | null false
`url` | string | null false
`icon_img_url` | string | null false
* has many art_softwares

## ArtSoftwares
**column name** | **data type** | **details**
----------- | --------- | -------
`id` | integer | null false, primary key
`art_id` | integer | null false, indexed
`software_id` | integer | null false, indexed
* join table
* belongs to softwares
* belongs to arts
