PostgreSQL

We use [PostgreSQL](https://www.postgresql.org/) to store all stateful data in each of the apps designed by Crowd Comic. We use the Heroku Postgres addon to host the Postgres databases. Internally, a combination [Sequelize](https://sequelize.org/) and [node-postgres](https://node-postgres.com/) are used to manage database queries.

### Data Table Schemas

Keep in mind that by default, Sequelize adds the `id` column to all data tables that extend Sequelize#Model. The `{ paranoid: true }` setting for models automatically generates the columns `created_at`, `updated_at`, `deleted_at` columns, allowing for soft deletion.

**These schemas are subject to change**

#### users

| column | type | description |
| ---    | ---  | ---         |
| id | SERIAL PRIMARY KEY | auto-generated |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-generated |
| deleted_at | TIMESTAMP | auto-generated |
| user_id | VARCHAR NOT NULL |  |
| user_tag | VARCHAR NOT NULL |  |
| display_name | VARCHAR NOT NULL |  |
| global_name | VARCHAR NOT NULL |  |


#### messages

| column | type | description |
| ---    | ---  | ---         |
| id | SERIAL PRIMARY KEY | auto-generated |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-generated |
| deleted_at | TIMESTAMP | auto-generated |
| content | VARCHAR NOT NULL | Message Content |
| author_id | VARCHAR NOT NULL |  discord UUID |
| message_id | VARCHAR NOT NULL | Message UUID |
| message_ts | VARCHAR NOT NULL | Message Timestamp (UTC) |


#### checkin_schedules

| column | type | description |
| ---    | ---  | ---         |
| id | SERIAL PRIMARY KEY | auto-generated |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-generated |
| deleted_at | TIMESTAMP | auto-generated |
| user_id | VARCHAR NOT NULL |  |
| utc_days | VARCHAR[] |  |
| utc_time | INT[2] |  |
| local_days | VARCHAR[] |  |
| local_time | INT[2] |  |

#### unavailable_schedules

| column | type | description |
| ---    | ---  | ---         |
| id | SERIAL PRIMARY KEY | auto-generated |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-generated |
| deleted_at | TIMESTAMP | auto-generated |
| user_id | VARCHAR NOT NULL |  |
| from_time | VARCHAR |  |
| to_time | VARCHAR |  |
| reason | VARCHAR |  |