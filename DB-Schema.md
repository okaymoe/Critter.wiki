![Critter](https://user-images.githubusercontent.com/97005259/182438137-f54473d6-3b44-41b0-b1d8-109e96abdc45.png)

## Users
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| username      | VARCHAR      |   Unique, Not Null  |
| name      | VARCHAR      |   Not Null  |
| bio     | VARCHAR      |   Not Null  |
| profileImg    | VARCHAR    |    |
| email      | VARCHAR      |   Unique, Not Null  |
| hashed_password    | VARCHAR      |   Not Null  |
| birthday    | VARCHAR      |   |
| location    | VARCHAR      |   |
| usersince    | timestamp      |   |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |


## Mutuals
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id           | integer       | PK, Not Null |
| follower_id      | integer      |   Not Null  |
| followed_id      | integer      |   Not Null  |

## Creets
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | VARCHAR      |   Not Null  |
| imageUrl     | VARCHAR      |  |
| content      | VARCHAR      |   Not Null |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

## Comments
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| userId      | VARCHAR      |   Not Null  |
| creetId      | int      |   Not Null  |
| content      | VARCHAR      |   Not Null |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

## Messages
| Column Name   | Data Type     | detail |
| ------------- |:-------------:| -----: |
| id            | integer       | PK, Not Null |
| content      | VARCHAR      |   Not Null  |
| userId      | integer      |   Not Null  |
| matchId      | integer      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |