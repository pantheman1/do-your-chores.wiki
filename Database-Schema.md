# Database Schema

## Workers

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| first_name | string | Not Null, 20 chars or less |
| last_name | string | Not Null, 20 chars or less |
| role | string | 30 chars or less |
| about_me | text |
| photo_url | string |
| username | string | Not Null, Unique, 20 chars or less |
| email | string | Unique, 100 chars or less |
| hashed_password | string.binary | Not Null |
| squad_id | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
--------------------------------------------------------
* A Worker can have many Chores
* A Worker can only have 1 Squad

***

## Chores

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | varchar | not null, 30 chars or less |
| user_id | integer | Foreign Key, Not Null |
| passport_status | string | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `user_id` references `Users` table.
* Sequelize `hasMany` Stamps association
* Sequelize `belongsTo` Users association

***

## Stamps

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| passport_id | integer | Foreign Key, Not Null |
| countries_id | integer | Foreign Key, Not Null |
| tags_id | integer | Foreign Key, Not Null |
| name | varchar | Not Null, 30 chars or less |
| detailed_location | string | Not Null |
| dates | datetime | Not Null |
| price | string | Not Null |
| review | text | Not Null |
| rating | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `passport_id` references `Passports` table.
* `countries_id` references `Countries` table.
* `tags_id` references `Stamps_Tags` table.
* Sequelize `belongsTo` `Passports` association.
* Sequelize `belongsTo` `Countries` association. 
* Sequelize `belongsTo` `Stamps_Tags` association.  

***

## Countries

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | Not Null, Unique |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Stamps` association.

***

## Stamp Tags

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | varchar | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Stamps` association.


***

## Diagram Visual
![](https://i.postimg.cc/0N76tRJL/Do-Your-Chores-Schema.jpg)