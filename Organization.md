- Organization
    - [Create Organization](#create-organization)
    - Find One Organization
    - Find All Organizations
    - Update One Organization
    - Delete One Organization
    - Organization Login

```js
  router.post("/create-organization", user.organization.create);
  router.get("/find-organization/:name", user.organization.find);
  router.get("/find-all-organizations", user.organization.findAll);
  router.put("/update-organization", user.organization.update);
  router.delete("/delete-organization", user.organization.delete);
  router.get("/organization-login", user.organization.login);
```

### Create Organization

**Path:** `/create-organization`

**Type:** `POST`

**Request:**
```js
{
    "name":"Test Name",
    "address": "Test Address",
    "dateJoined": "Wed Nov 14 2018 14:22:20 GMT-0800 (Pacific Standard Time)",
    "password": "password",
    "email": "test@test.com"
}
```
**Response:**

_Success:_ 
```js
{
    "success": true,
    "userDetails": {
        "name":"Test Name",
        "address": "Test Address",
        "email": "test@test.com"
    }
}
```
_Failure:_
```js
{
    "success": false,
    "error": {
        "cause":"Test error response"
    }
}
```


### Find One Organization

**Path:** `/find-organization/:organization name:`

**Type:** `GET`

**Request:**
```js
{
    "name":"Test Name",
    "address": "Test Address",
    "dateJoined": "Wed Nov 14 2018 14:22:20 GMT-0800 (Pacific Standard Time)",
    "password": "password",
    "email": "test@test.com"
}
```
**Response:**

_Success:_ 
```js
{
    "success": true,
    "userDetails": {
        "name":"Test Name",
        "address": "Test Address",
        "email": "test@test.com"
    }
}
```
_Failure:_
```js
{
    "success": false,
    "error": {
        "cause":"Test error response"
    }
}
```