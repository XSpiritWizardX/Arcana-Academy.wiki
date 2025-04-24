### DATABASE SCHEMA
## Image 
![Screenshot 2025-04-24 075939](https://github.com/user-attachments/assets/330a200f-fa92-4b1b-8e9b-5b644a4f042f)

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
  name varchar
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
  spellbook_id integer
  name varchar
  description varchar
  damage numeral
  cost numeral
  mana_cost numeral
  element varchar
}

Table spell_images {
  id integer [primary key]
  spell_id integer
  url varchar
}

Table spellbooks {
  id integer [primary key]
  user_id integer
  class varchar
  name varchar
}

Table potions {
  id integer [primary key]
  potionbag_id integer
  name varchar
  decription varchar
  regeneration numeral
  cost numeral
  type varchar
  element varchar
}

Table potion_images{
  id integer [primary key]
  potion_id integer
  url varchar
}

Table potionbags{
  id integer [primary key]
  user_id integer
  class varchar
  name varchar
}

Table background_images {
  id integer [primary key]
  url varchar
  
}

Table stages {
  id integer [primary key]
  monster_id integer
  player_id integer
  background_id integer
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
}

Table monsterimages {
  id integer [primary key]
  monster_id integer
  url varchar
  preview boolean

}


Table swords {
  id integer [primary key]
  armory_id integer
  name varchar
  decription varchar
  damage numeral
  cost numeral
  mana_cost numeral
  element varchar
}

Table sword_images{
  id integer [primary key]
  sword_id integer
  url varchar
}

Table sword_gallery {
  id integer [primary key]
  user_id integer
  class varchar
  name varchar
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


Ref: "users"."id" < "potionbags"."user_id"

Ref: "users"."id" < "spellbooks"."user_id"

Ref: "spellbooks"."id" < "spells"."spellbook_id"

Ref: "potionbags"."id" < "potions"."potionbag_id"


Ref: "schedules"."event_id" < "events"."id"

Ref: "monsters"."id" < "monsterimages"."monster_id"


Ref: "stages"."monster_id" < "monsters"."id"

Ref: "stages"."background_id" < "background_images"."id"

Ref: "spell_images"."spell_id" - "spells"."id"

Ref: "potion_images"."potion_id" - "potions"."id"

Ref: "sword_images"."sword_id" - "swords"."id"

Ref: "users"."id" < "sword_gallery"."user_id"

Ref: "sword_gallery"."id" < "swords"."armory_id"

Ref: "users"."id" < "players"."user_id"

Ref: "players"."id" < "stages"."player_id"
### END OF WIKI PAGE