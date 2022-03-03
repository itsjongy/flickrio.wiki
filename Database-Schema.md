![flickrshema](https://user-images.githubusercontent.com/93240032/156478345-ac383aca-77c4-4dd0-9449-26a9af1e14e3.jpg)
# Users
| colum
n name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| email          | varchar   | not null, unique      |

# Photos
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| imageUrl       | varchar   | not null              |
| content        | text      | not null              |

# Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| imageId        | integer   | references Image (image.id)|
| comment        | text      | not null              |


