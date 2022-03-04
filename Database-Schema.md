![image](https://user-images.githubusercontent.com/93240032/156824681-a3eafc88-dcb0-4030-8b68-b526276f5eb7.png)
https://dbdiagram.io/d/622260c654f9ad109a6067d3
# Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| email          | varchar   | not null, unique      |

# Images
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, references User (user.id)|
| imageUrl       | varchar   | not null              |
| content        | text      | not null              |

# Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | not null, references User (user.id)|
| imageId        | integer   | not null, references Image (image.id)|
| comment        | text      | not null              |


