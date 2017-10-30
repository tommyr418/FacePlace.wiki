# Database Schema

## users
 | Column Name | Data type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | fname | string | not null, indexed |
 | lname | string | not null, indexed | 
 | email | string | not null, indexed, unique | 
 | img_url | string | not null | 
 | birthdate | string | not null |
 | sex | string | not null | 
 | password_digest | string | not null |
 | session token | string | not null |
 | created_at | datetime | not null | 
 | updated_at | datetime | not null |  

## profiles
 | Column Name | Data Type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | user_id | int | not null, foreign key | 
 | category | string | not null | 
 | sub-category | string | not null | 
 | value | string | not null |  
 | created_at | datetime | not null |
 | updated_at | datetime | not null | 


## friends
 | Column Name | Data Type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | requester_id | int | not null, foreign key | 
 | recipient_id | int | not null, foreign key | 
 | created_at | datetime | not null |
 | updated_at | datetime | not null | 

## friend-requests
 | Column Name | Data Type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | requester_id | int | not null, foreign key | 
 | recipient_id | int | not null, foreign key |
 | status | string | not null, defaul: 'pending' |
 | created_at | datetime | not null |
 | updated_at | datetime | not null | 

## posts 
 | Column Name | Data Type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | author_id | int | not null, foreign key | 
 | wall_id | int | not null, foreign key | 
 | body | text | not null | 
 | created_at | datetime | not null |
 | updated_at | datetime | not null | 
 
## comments 
 | Column Name | Data Type | Details | 
 | - | - | - | 
 | id | int | not null, primary key | 
 | author_id | int | not null, foreign key | 
 | post_id | int | not null, foreign key | 
 | body | text | not null | 
 | created_at | datetime | not null |
 | updated_at | datetime | not null | 