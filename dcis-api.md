GET : https://infrescue.cf/api/v1/dcis

GET by name (search) : https://infrescue.cf/api/v1/dcis?name={name}

GET by id : https://infrescue.cf/api/v1/dcis/{id}

GET all the drugs for a DCI : https://infrescue.cf/api/v1/dcis/{dciId}/drugs

-------------------------------------------------------------------

**POST, PUT and DELETE methods need you to be logged in, using the api_token in the Authorization header of the request**

**Example :**
```
Content-Type: application/json
Authorization: Bearer vh7xP7zG9aqvsO5mPYGVruMEq5X6csUgIPdhTW7UP1cwEwNywLmDdHe8jsib
```

-------------------------------------------------------------------

POST (create) : https://infrescue.cf/api/v1/dcis

Example of JSON : 

```
{
    "name": "TEST"
}
```

-------------------------------------------------------------------

PUT (update) : https://infrescue.cf/api/v1/dcis/{id}

Example of JSON : 

```
{
    "name": "TEST_UPDATE"
}
```

-------------------------------------------------------------------

DELETE (destroy) : https://infrescue.cf/api/v1/dcis/{id}