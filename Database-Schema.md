## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| email          | varchar   | not null, unique      |

## Albums
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| title          | varchar   | not null              |

## Images
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| albumId        | integer   | references Album (album.id)|
| imageUrl       | varchar   | not null              |
| content        | text      | not null              |

## Comments
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| userId         | integer   | references User (user.id)|
| imageId        | integer   | references Image (image.id)|
| comment        | text      | not null              |