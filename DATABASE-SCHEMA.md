### DATABASE SCHEMA
## Image 
![image](https://github.com/user-attachments/assets/be8a7e79-fa47-43a8-9789-921f859f9294)


## SQL simplified
Table users {
  id integer [primary key]
  first_name varchar
  last_name varchar
  username varchar
  email varchar
  password varchar
}

Table players {
  id integer [primary key]
  user_id integer
  url varchar
  name varchar
  race varchar
  class varchar
  element varchar
  level numeral
  xp numeral
  gold numeral
  health numeral
  mana numeral
  damage numeral
  speed numeral
  strength numeral
  intellect numeral
  dexterity numeral
  vitality numeral
}

Table spells {
  id integer [primary key]
  user_id integer
  url varchar
  name varchar
  description varchar
  damage numeral
  cost numeral
  mana_cost numeral
  element varchar
}

Table potions {
  id integer [primary key]
  user_id integer
  url varchar
  name varchar
  decription varchar
  regeneration numeral
  cost numeral
  type varchar
  element varchar
}

Table stages {
  id integer [primary key]
  url varchar
  element varchar
  description varchar
}

Table monsters{
  id integer [primary key]
  health numeral
  element varchar
  name varchar
  gold_drop integer
  description varchar
  url varchar
}

Table swords {
  id integer [primary key]
  user_id integer
  name varchar
  url varchar
  decription varchar
  damage numeral
  cost numeral
  mana_cost numeral
  element varchar
}

Table reviews {
  id integer [primary key]
  user_id integer
  title varchar
  description varchar
  rating numeral
}

Table schedules {
  id integer [primary key]
  user_id integer
  event_id integer
  description varchar

}

Table events {
  id integer [primary key]
  name varchar
  description varchar
  time varchar
  date varchar
}





Ref: "users"."id" < "reviews"."user_id"

Ref: "users"."id" < "schedules"."user_id"

Ref: "schedules"."event_id" < "events"."id"

Ref: "users"."id" < "players"."user_id"



Ref: "users"."id" < "spells"."user_id"

Ref: "users"."id" < "potions"."user_id"

Ref: "users"."id" < "swords"."user_id"

### END OF WIKI PAGE