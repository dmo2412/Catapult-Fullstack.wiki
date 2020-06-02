# Users

| Column Name     | Data Type | Details                         
|-----------------|-----------|---------------------------------
| id              | integer   | not null, primary key           
| username        | string    | not null, unique: true, indexed 
| name            | string    | not null                        
| email           | string    | not null, unique: true, indexed 
| password_digest | string    | not null                        
| session_token   | string    | not null, unique: true, indexed 
| created_at      | datetime  | not null                        
| updated_at      | datetime  | not null 
* id joins with projects and backings  


# Projects

| Column Name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| title        | string    | not null              |
| category_id  | integer   | not null, indexed     |
| creator_id   | integer   | not null, indexed     |
| funding_goal | integer   |                       |
| description  | string    |                       |
| pledged      | integer   |                       |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |
| location     | string    | not null              |
| close_date   | date      | not null              |
* category_id joins with categories
* id joins with backings
* creator_id joins with users

# Categories

| Column Name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| title        | string    | not null              |

# Backings

| Column Name     | Data Type | Details                         
|-----------------|-----------|---------------------------------
| id              | integer   | not null, primary key           
| backer_id       | integer   | not null, indexed 
| amount_pledged  | integer   | not null                        
| project_id      | integer   | not null, indexed 
| created_at      | datetime  | not null                        
| updated_at      | datetime  | not null  

* backer_id joins users
* project_id joins projects 

                  

