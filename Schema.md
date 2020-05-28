# `Users`
| Column | Datatype | Details |
| -------- | -------- | -------- |
| `id` | integer | not null, primary key, unique |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `index on` username, unique: true
* `index on` email, unique: true
* `index on` session_token, unique: true

# `Questions`
| Column | Datatype | Details |
| -------- | -------- | -------- |
| `id` | integer | not null, primary key, unique |
| `question` | string | not null, indexed, unique |
| `question_author_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `question_author_id` references users