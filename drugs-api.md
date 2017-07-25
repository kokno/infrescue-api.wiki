GET : https://infrescue.cf/api/v1/drugs

GET by name (search) : https://infrescue.cf/api/v1/drugs?name={name}

GET by id : https://infrescue.cf/api/v1/drugs/{id}

GET all the batches for a drug : https://infrescue.cf/api/v1/drugs/{drugId}/batches

-------------------------------------------------------------------

**POST, PUT and DELETE methods need you to be logged in, using the api_token in the Authorization header of the request**

**Example :**
```
Content-Type: application/json
Authorization: Bearer vh7xP7zG9aqvsO5mPYGVruMEq5X6csUgIPdhTW7UP1cwEwNywLmDdHe8jsib
```

-------------------------------------------------------------------

POST (create) : https://infrescue.cf/api/v1/drugs

Example of JSON : 

```
{
    "name": "TEST",
    "dci_id": 1,
    "category_id": 1
}
```

-------------------------------------------------------------------

PUT (update) : https://infrescue.cf/api/v1/drugs/{id}

Example of JSON : 

```
{
    "name": "TEST_UPDATE",
    "dci_id": 2,
}
```

-------------------------------------------------------------------

DELETE (destroy) : https://infrescue.cf/api/v1/drugs/{id}