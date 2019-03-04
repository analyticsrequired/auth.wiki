## Preq

* NODE_ENV=local
* JWT_SECRET="some secret string"
* DATABASE_URL="database url"
  * Required in production

## Installation

1. Clone the repository
2. Run `yarn install` or npm if you prefer.

## Running

1. Run `npm run start:dev`

## Bootstrapping

An admin user will need to be inserted in to the database.

```SQL
INSERT INTO users (username, password, scope) VALUES ('username', 'password', 'admin');
```