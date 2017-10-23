# Database Schema

## users
 | Column Name | Data type | Details | 
 | ----------- | --------- | ------- | 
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