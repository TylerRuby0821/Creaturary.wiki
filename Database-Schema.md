The database schema for Creaturary is fairly straight forward.

# Users
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|username       | string    |not null, unique
|email	        | string    |not null, indexed, unique
|profilePic     | aws?      |allow null, replace with default image
|hashedPassword | string    |not null
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Unique index on Username
* Unique index on Email

# Creatures
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|name           | string    |not null, unique
|description	| text      |not null
|tagId          |integer    |not null
|pictures       | AWS?      |input or default image 
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Unique index on Name, as to not flood database with multiple of same creature

# Tags
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|type           | string    |not null, unique
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Unique index on type, So tags can not be multiplied
* One to many relationship between tags/creatures
  * (Creatures can only have one tag, but a tag can have many creatures)


# User - Favorites
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|userId         |integer    | Foreign Key - Users
|creatureId     |integer    | Foreign Key - Creature
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Joins table between user/creature, marking it as a favorite of that user.

# BONUS: Likes
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null