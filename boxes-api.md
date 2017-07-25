GET : https://infrescue.cf/api/v1/boxes

GET by name or number (search) : https://infrescue.cf/api/v1/boxes?name={name || number}

GET by id : https://infrescue.cf/api/v1/boxes/{id}

GET all the batches for a box : https://infrescue.cf/api/v1/boxes/{boxId}/batches

-------------------------------------------------------------------

**POST, PUT and DELETE methods need you to be logged in, using the api_token in the Authorization header of the request**

**Example :**
```
Content-Type: application/json
Authorization: Bearer vh7xP7zG9aqvsO5mPYGVruMEq5X6csUgIPdhTW7UP1cwEwNywLmDdHe8jsib
```

-------------------------------------------------------------------

POST (create) : https://infrescue.cf/api/v1/boxes

Example of JSON : 

```
{
    "name": "TEST",
    "number": 410
}
```

-------------------------------------------------------------------

PUT (update) : https://infrescue.cf/api/v1/boxes/{id}

Example of JSON : 

```
{
    "name": "TEST_UPDATE",
    "number": 413,
}
```

-------------------------------------------------------------------

DELETE (destroy) : https://infrescue.cf/api/v1/boxes/{id}