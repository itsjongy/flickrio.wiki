![image](https://user-images.githubusercontent.com/93240032/156824554-ede6ce9e-03cd-40a1-9e0e-7d4bef57b672.png)# Users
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


