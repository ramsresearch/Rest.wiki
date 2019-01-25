### What is REST(REpresentational State Transfer)?

 - **Architecture style** for building APIs / networked applications
 - **Stateless**, Client Server protocol and almost always **HTTP**
 - Treats **server objects** as resources that can be **CRUD**
 
### HTTP Methods
 - GET: Retrieves data from a resource 
 - POST: submit data to a specified resource ( CREATE)
 - PUT: Update specified Resource (Full UPDATE)
 - DELETE: Removes specified Resource

 - HEAD: Same as Get but doesn't return body
 - OPTIONS: Returns supported HTTP methods
 - PATCH: Update a resource partially

### Methods that should be Idempotent

GET, PUT, DELETE, HEAD

### URL Formats

 - GET: https://mysite.ccom/api/users
 - GET: https://mysite.ccom/api/users/1 OR https://mysite.ccom/api/users/details/2
 - POST: https://mysite.ccom/api/users 
 - PUT: https://mysite.ccom/api/users/1 OR https://mysite.ccom/api/users/update/2
 - DELTE: https://mysite.ccom/api/users/1 OR https://mysite.ccom/api/users/delete/1

### Authentication / Authorisation

OAUTH


### Random
How would you find how long a HTTP response is going to be cached?
Cache-Control:max-age=3600 


