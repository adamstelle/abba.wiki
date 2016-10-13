## POST /api/signup  

This route is what allows an user to sign up in our app.  

### Expected Headers: 

``` json
{ 
  "host": "localhost:3000",
  "accept-encoding": "gzip, deflate",
  "user-agent": "node-superagent/2.3.0",
  "content-type": "application/json",
  "content-length": "31",
  "connection": "close", 
} 
```

### Expected Body:

```json
{ 
  "email": "laboris-ex@test.com" 
},
  
```

---

## GET /api/login  

This route is what allows an user to login in our app.  

### Expected Headers: 

``` json
{ 
  "host": "localhost:3000",
  "accept-encoding": "gzip, deflate",
  "user-agent": "node-superagent/2.3.0",
  "authorization": "Basic YWxpcXVhLWFkaXBpc2ljaW5nQHRlc3QuY29tOndyb25ncGFzcw==",
  "connection": "close", 
} 
```

### Expected Body:

```json
{ 
  "email": "aliqua-adipisicing@test.com", 
  "password": "wrongpass",
} 
```