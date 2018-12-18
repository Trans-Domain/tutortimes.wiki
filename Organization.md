- Organization
    - Create Organization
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