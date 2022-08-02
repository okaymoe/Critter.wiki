![dbschema](https://user-images.githubusercontent.com/97005259/182256780-70c047ea-8fdb-4e53-aa88-b9b8e724b25c.png)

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
| userId1      | integer      |   Not Null  |
| userId2      | integer      |   Not Null  |
| createdAt    | timestamp      |   Not Null  |
| updatedAt    | timestamp      |   Not Null  |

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