## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | 20 chars or less |
| username | string | Not Null, Unique, 20 chars or less |
| email | string | Unique, 100 chars or less |
| role | string | 30 chars or less |
| about_me | text |
| favorite_thing_to_clean | string 50 chars or less |
| hashed_password | string.binary | Not Null |
| squad_id | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
--------------------------------------------------------
* `squad_id` references the `Squad` table
* Sequelize `hasMany` `Chores` association.
* Sequelize `belongsTo` `Squad` association.  

***

## Chores

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | not null, 255 chars or less |
| due_date | date |
| description | text |
| estimated_time | integer |
| isComplete | boolean | default: false |
| zone_id | integer | Foreign Key, Not Null |
| user_id | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `zone_id` references `Zone` table
* `user_id` references `Users` table
* Sequelize `belongsTo` `Users` association.
* Sequelize `belongsTo` `Zone` association.  

***

## Zone

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| location | string | Not Null, 100 chars or less |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Chores` association.
* Sequelize `belongsTo` `Squad` association.  

***

## Squad

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | Not Null, 100 chars or less |
| zone_id | integer | Foreign Key, Not Null |
| description | text |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Users` association.
* Sequelize `hasMany` `Zones` association.

***

## Diagram Visual
![](https://i.postimg.cc/j55yxVkj/Do-Your-Chores-Schema.jpg)