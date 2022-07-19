# Postgres Database Schema

## `users`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many reviews`
* `has_many favorited_restaurants`

## `restaurants`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| name | string | not null, indexed, unique |
| description | text | not null |
| address | string | not null |
| phone_number | string | not null |
| menu | string | not null |
| price_range | string | not null |
| food_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `name, unique: true`
* `has_many reservations`
* `has_many reviews`

## `reservations`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | indexed, foreign key |
| restaurant_id | integer | not null, indexed, foreign key |
| first_name | string | not null |
| last_name | string | not null |
| date | string | not null |
| time | string | not null |
| party_size | integer | not null |
| phone_number | string | not null |
| email | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `user_id, restaurant_id`
* `belongs_to user`, optional: true (because logged out users should be able to make reservations)
* `belongs_to restaurant`

## `reviews`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| restaurant_id | integer | not null, indexed, foreign key |
| body | text | |
| overall_rating | integer | not null |
| food_rating | integer | not null |
| service_rating | integer | not null |
| ambience_rating | integer | not null |
| value_rating | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `user_id, restaurant_id`
* `belongs_to user`
* `belongs_to restaurant`

## `favorites`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| restaurant_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `user_id, restaurant_id`
* `belongs_to user`
* `belongs_to restaurant`