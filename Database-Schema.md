Schema for PostgresQL using SQLAlchemy ORM

![Skybnb Database Schema](https://drive.google.com/uc?export=view&id=1sJLcUi7CNP679vWAmN86Ite5lOduvDkI)

# `USERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `full_name` | varchar | not null, unique |
| `email` | varchar | not null, unique      |
| `hashed_password` | varchar | not Null|


# `Spots`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `title` | string(255)|  not null   |
| `Lng` | Numeric| not null   |
| `Lat` | Numeric| not null   |
| `Address` | String(255)| not null   |
| `description` | text|  |
| `price` | numeric| not null   |
| `pictures` | string| not null   |
| `host_id` | Integer| not null   |
