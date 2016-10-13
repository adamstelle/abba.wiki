## POST /api/residence
This route is what allows a user to sign up in our app.

### Expected Headers:
```json
{ "x-powered-by": "Express",
  "content-type": "application/json; charset=utf-8",
  "content-length": "283",
  "etag": "W/11b-NeU0PyIqRKs7MsJ0uKYRrQ",
  "date": "Thu, 13 Oct 2016 21:32:52 GMT",
  "connection": "close"
 }
```
### Expected Body:
```json
{ "__v": 0,
  "dateBuilt": "2016-10-13T21:36:58.466Z",
  "sqft": "300",
  "type": "apartment",
  "street": "100 first street",
  "city": "seattle",
  "state": "WA",
  "zip": "12345",
  "address": "100 first street, seattle, WA 12345",
  "userID": "57fffe7a2f09073bc9d944fd",
  "_id": "57fffe7a2f09073bc9d944ff",
  "bedrooms": [] 
}

```

## GET /api/residence/:id
This route is what allows a user to return a residence in our app.

### Expected Headers:
```json
{ "x-powered-by": "Express",
  "content-type": "application/json; charset=utf-8",
  "content-length": "253",
  "etag": "W/11b-NeU0PyIqRKs7MsJ0uKYRrQ",
  "date": "Thu, 13 Oct 2016 21:32:52 GMT",
  "connection": "close"
 }
```
### Expected Body:
```json
{ "__v": 0,
  "dateBuilt": "2016-10-13T21:36:58.466Z",
  "sqft": "300",
  "type": "condo",
  "street": "1234 Example Road",
  "city": "seattle",
  "state": "WA",
  "zip": "12345",
  "address": "100 first street, seattle, WA 12345",
  "userID": "57fffe7a2f09073bc9d944fd",
  "_id": "57fffe7a2f09073bc9d944ff",
  "bedrooms": [] 
}

```
## PUT /api/residence/:id

## DELETE /api/residence/:id
This route is what allows a user to delete a residence using residence-Id in our app.

### Expected Headers:
```json
{ "x-powered-by": "Express",
  "content-type": "application/json; charset=utf-8",
  "content-length": "283",
  "etag": "W/11b-NeU0PyIqRKs7MsJ0uKYRrQ",
  "date": "Thu, 13 Oct 2016 21:32:52 GMT",
  "connection": "close"
 }
```
### Expected Body:
```json
{}

```