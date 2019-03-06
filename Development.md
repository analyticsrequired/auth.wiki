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

A database migration runs on a fresh/reset database that will output an invitation JWT to be used on register endpoint.

### Example Payload

```javascript
{
  "id": "admin",
  "permissions": [
    "invitation"
  ],
  "inviter": null,
  "grant": [
    "admin"
  ],
  "iat": 1551906362
}
```