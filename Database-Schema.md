![flickrshema](https://user-images.githubusercontent.com/93240032/156282737-202180ec-13e3-4147-be2b-8af544b5016a.jpg)
# Users
| column name    | data type | details               |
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


