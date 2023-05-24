# Users
| column name                            | data-type                   | details                                        |
|----------------------------------------|-----------------------------|------------------------------------------------|
| id                                     | bigint                      | not null, primary key                          |
| username                               | string                      | not null, indexed, unique                      |
| email                                  | string                      | not null, indexed, unique                      |
| password\_digest                       | string                      | not null                                       |
| session\_token                         | string                      | not null, indexed, unique                      |

* Index on username, unique: true
* Index on email, unique: true
* Index on session_token, unique: true
* has_many reviews
* has_many favorites

| Column Name      | Data Type | Details                 |
|------------------|-----------|-------------------------|
| id               | bigint    | not null, primary key   |
| name             | string    | not null                |
| address          | string    | not null                |
| city             | string    | not null                |
| state            | string    | not null                |
| zip_code         | bigint    | not null                |
| cuisine          | string    | not null                |
| food_rating      | float     |                         |
| service_rating   | float     |                         |
| ambience_rating  | float     |                         |
| value_rating     | float     |                         |
| phone            | string    |                         |
| website          | string    |                         |
| price            | string    |                         |

* Index on name
* Index on cuisine
* has_many reviews



# Reservations
| Column Name       | Data Type | Details                            |
|-------------------|-----------|------------------------------------|
| id                | bigint    | not null, primary key              |
| user_id           | bigint    | not null, foreign key              |
| restaurant_id     | bigint    | not null, foreign key              |
| reservation_date  | date      | not null                           |
| reservation_time  | time      | not null                           |
| party_size        | integer   | not null                           |
| notes             | text      |                                    |

* Index on user_id
* Index on restaurant_id
* belongs_to :user, class_name: 'User'
* belongs_to :restaurant, class_name: 'Restaurant'

# Reviews
| Column Name    | Data Type | Details                        |
|----------------|-----------|--------------------------------|
| id             | bigint    | not null, primary key          |
| author_id      | integer   | not null, foreign key          |
| restaurant_id  | integer   | not null, foreign key          |
| body           | string    |                                |
| food_rating    | integer   | not null                       |
| service_rating | integer   | not null                       |
| ambience_rating| integer   | not null                       |
| value_rating   | integer   | not null                       |

* Index on author_id, unique: true
* author_id references users
* restaurant_id references restaurants
* belongs_to :author, class_name: 'User'
* belongs_to :restaurant, class_name: 'Restaurant'


# Favorites
| column name   | data-type | details                        |
|---------------|-----------|--------------------------------|
| id            | bigint    | not null, primary key          |
| user_id       | bigint    | not null, indexed, foreign key |
| restaurant_id | bigint    | not null, indexed, foreign key |

* Index on [:user_id, :restaurant_id], unique: true
* user_id references users
* restaurant_id references restaurants
* belongs_to user, class_name: 'User'
* belongs_to restaurant, class_name: 'Restaurant'