GET : https://infrescue.cf/api/v1/batches

GET by id : https://infrescue.cf/api/v1/batches/{id}

-------------------------------------------------------------------

**POST, PUT and DELETE methods need you to be logged in, using the api_token in the Authorization header of the request**

**Example :**
```
Content-Type: application/json
Authorization: Bearer vh7xP7zG9aqvsO5mPYGVruMEq5X6csUgIPdhTW7UP1cwEwNywLmDdHe8jsib
```

-------------------------------------------------------------------

POST (create) : https://infrescue.cf/api/v1/batches

Example of JSON : 

```
{
    "dosage": "amp 1mg/6ml",
    "DLU": "01/12/17",
    "drug_id": 1,
    "box_id": 1,
    "quantity": 2,
    "dotationU7": "80"
}
```

-------------------------------------------------------------------

PUT (update) : https://infrescue.cf/api/v1/batches/{id}

Example of JSON : 

```
{
    "dosage": "amp 1mg/6ml",
    "DLU": "01/12/17",
    "drug_id": 1,
    "box_id": 1,
    "quantity": 3,
    "dotationU7": "80"
}
```

-------------------------------------------------------------------

DELETE (destroy) : https://infrescue.cf/api/v1/batches/{id}