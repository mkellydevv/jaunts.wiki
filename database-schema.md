![Schema: https://ibb.co/vjWvy4F](https://i.ibb.co/nLy8dMG/schema.png)

Table trails {
  id int [pk]
  userId int [ref: > users.id]
  name varchar
  region varchar
  curated boolean
  overview varchar
  description varchar
  difficulty Enum
  length float
  elevation_gain int
  route_type Enum
  duration_hours int
  duration_minutes int
  default_rating int
  default_weighting int
}

Table users {
  id int [pk]
  username varchar
  email varchar
  hashedPassword varchar
}

Table jaunts {
  id int [pk]
  trail_id int [ref: > trails.id]
  list_id int [ref: > lists.id]
  completed boolean
  review varchar
  rating int
  blurb varchar
  start_date date
  end_date date
}

Table lists {
  id int [pk]
  userId int [ref: > users.id]
  name varchar
  blurb varchar
}

Table tags {
  id int [pk]
  name varchar
}

Table tags_trails {
  tag_id int [ref: > tags.id]
  trail_id int [ref: > trails.id]
}
