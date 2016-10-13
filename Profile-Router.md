## POST /api/profile

Allows users to create profile

### Expected Headers
```json
{ "x-powered-by": "Express",
  "content-type": "application/json; charset=utf-8",
  "content-length": "176",
  "etag": "W/'b0-oLrFRjOfGXnGCWvWsEZI+g'",
  "date": "Thu, 13 Oct 2016 22:13:54 GMT",
  "connection": "close"
 }
```

### Expected Body
```json
{ "__v": 0,
  "firstName": "abba",
  "lastName": "team",
  "phone": 4255555555,
  "email": "testy@test.com",
  "status": "owner",
  "userID": "580003ac8a1f46c104edc81e",
  "_id": "580003ac8a1f46c104edc81f" }
```

## GET, PUT, DELETE /api/profile/:profID

Allows users to read, update, or delete their profile.

### Expected Headers
```json
{ "x-powered-by": "Express",
  "content-type": "application/json; charset=utf-8",
  "content-length": "189",
  "etag": "W/'bd-B/K69yxUsviVVDdVQo8Akw'",
  "date": "Thu, 13 Oct 2016 22:01:21 GMT",
  "connection": "close" }
```

### Expected Body
```json
{ "_id": "58000431ca5970c12c6c84fd",
  "firstName": "abba",
  "lastName": "team",
  "phone": 4255555555,
  "email": "incididunt-labore@slug.slug",
  "status": "owner",
  "userID": "58000431ca5970c12c6c84fc",
  "__v": 0 }
```

## POST /api/profile/:profID/photo

## DELETE /api/profile/:profID/photo/:id

