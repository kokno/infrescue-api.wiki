GET : https://infrescue.cf/api/v1/orders

GET by id : https://infrescue.cf/api/v1/orders/{id}

-------------------------------------------------------------------

**POST method need you to be logged in, using the api_token in the Authorization header of the request**

**Example :**
```
Content-Type: application/json
Authorization: Bearer vh7xP7zG9aqvsO5mPYGVruMEq5X6csUgIPdhTW7UP1cwEwNywLmDdHe8jsib
```

-------------------------------------------------------------------

POST (create) : https://infrescue.cf/api/v1/orders

Example of JSON : 

```
{
    "batch_id": 5,
    "user_id": 1,
    "quantity": 10
}
```