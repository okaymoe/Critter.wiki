![Critter (1)](https://user-images.githubusercontent.com/97005259/182438983-800b3e3e-383a-417f-9d06-7e6bb0f718ec.png)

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