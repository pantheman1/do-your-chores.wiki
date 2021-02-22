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
* `squad_id` references the `Squad` table
* A Worker can have many Chores
* A Worker can only have one Squad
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
| estimated_time | float |
| isComplete | boolean |
| zone_id | integer | Foreign Key, Not Null |
| worker_id | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `zone_id` references `Zone` table
* `worker_id` references `Workers` table
* Sequelize `belongsTo` `Workers` association.
* Sequelize `belongsTo` `Zone` association.  

***

## Zone

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| name | string | Not Null, 30 chars or less |
| location | string | Not Null |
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
| name | string | Not Null, Unique |
| zone_id | integer | Foreign Key, Not Null |
| description | text |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Sequelize `hasMany` `Workers` association.

***

## Diagram Visual
![](https://i.postimg.cc/0N76tRJL/Do-Your-Chores-Schema.jpg)