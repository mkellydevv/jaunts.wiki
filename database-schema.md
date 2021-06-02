![Schema: https://ibb.co/vjWvy4F](https://i.ibb.co/nLy8dMG/schema.png)

Table trails {
  id int [pk]
  curated boolean
}

Table users {
  id int [pk]
  username varchar
  email varchar
  hashedPassword varchar
}

Table jaunts {
  id int [pk]
  userId int [ref: > users.id]
  trailId int [ref: > trails.id] 
  completed Enum
  completedOn datetime
  review varchar
  rating int
  blurb varchar
}

Table jaunts_lists {
  jauntId int [ref: > lists.id] 
  listId int [ref: > jaunts.id]
  order int
}

Table lists {
  id int [pk]
  userId int [ref: > users.id]
  name varchar
  blurb varchar
}
