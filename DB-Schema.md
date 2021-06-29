# Users
* id = integer, pk
* username = string, unique
* email = string, unique
* hashedPassword = string.binary
* image = text

# Sports
* id = integer, pk
* name = string, unique
* description = text

# States
* id = integer, pk
* name = string, unique
* abbrv = string, unique

# Cities
* id = integer, pk
* name = string
* state_id integer, fk(state.id)

# Locations
* id = integer, pk
* name = string, unique
* city_id = integer, fk(city.id)
* description = text
* image = text
* website = text
* address = string

# Events
* id = integer, pk
* host = integer, fk(users.id)
* name = string
* description = text
* location_id = integer, fk(location.id)
* sport_id = integer, fk(sport.id)
* when = date


# Categories
* id = integer, pk
* name = string, unique

# Tricks
* id = integer, pk
* sport_id = integer, fk(sport.id)
* name = string, unique
* category_id = integer, fk(category.id)
* description = text

# Riders
* id = integer, pk
* user_id = integer, fk(user.id)
* event_id = integer, fk(event.id)

# Abilities
* id = integer, pk
* user_id = integer, fk(user.id)
* trick_id = integer, fk(trick.id)

