### 1. User
    * GET /users/:id/ => gets a single users info
    * GET /users/:id/requests => gets all the requests of a single user/developer
    * GET /users/:id/recommendations=> gets all the recommendations of a single user/developer
    * GET /users/:id/ratings=> gets all the ratings of a single user/developer
    * GET /users => loads several users for the feed or for search
    * PUT /users/:id/ => edit a users bio, image, address by id
    * POST /users => create a new user
    * DELETE /users/:id/ => delete a single user by their id

### 2. Request
    * GET /requests/:id/ => gets a single request by a specific id
    * PUT /requests/:id/ => edit a single request by its id
    * POST /requests => create a new request
    * DELETE /requests/:id/ => delete a single request by its id

### 3. Recommendation
    * GET /recommendations/:id/ => gets a single recommendation by a specific id
    * PUT /recommendations/:id/ => edit a single recommendation by its id
    * POST /recommendations=> create a new request
    * DELETE /recommendations/:id/ => delete a single recommendation by its id

### 4. Rating
    * GET /ratings/:id/ => gets a single rating by a specific id
    * POST /ratings => create a new rating
    * DELETE /ratings/:id/ => delete a single rating by its id

### 5. Session
    * GET /session => restore a user session
    * POST /session => login as user
    * DELETE /session => logout of user by clearing token
