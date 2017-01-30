# Operation and Server Endpoints

All endpoints respond with 200 for successful operation and additional status codes as specified. Required roles in _italics_ and if a required role is not possessed status *403* is returned.

### Log In
**POST /login**

Expects URL parameter 'username' and body argument 'password'. **401** if bad credentials.

### Log Out
**GET /logout**

### User Details
**GET|PUT /user**

Get or set details for the logged in user. **403** if not logged in. PUT method expects body arguments for user details including 'password'. **401** if bad password given when using PUT method.

### User Admin
**GET|POST /user/admin** _Admin_

Get a user report, listing each user with a booking summary, or update user details. POST method expects user details in the body and returns **401** if 'password' is not the admin's password, **409** if a user with specified username already exists, and **400** if a required user detail field is missing.

### Application root
**GET|POST /**

Redirects to /static/index.html

### Favicon
**GET /favicon.ico**

Serves a favicon.

### Enumerations definitions
**GET /enum**

**POST /enum/\<field\>** _Admin_

Endpoint for getting and updating enumerations.

### Asset search
**GET /search**

**GET /search/../../..**

Search assets. Supports a range of filters and options, including URL arguments 'q' (free-text search/filter), 'start' (index of first asset), 'rows' (number of assets returned), 'sort', 'order' and 'facets'.

### Direct asset access
**POST /asset** _Admin, Book, View_

**GET|PUT|DELETE /asset/\<asset_id\>** _Admin, Book, View_

*404* if asset does not exist (GET only). *400* if asset data is not valid (for PUT and POST).

### File attachment access
**GET|POST /file/\<asset_id\>**

**GET|DELETE /file/\<asset_id\>/\<attachment_id\>**

**GET /file/\<asset_id\>/\<attachment_id\>/\<filename\>**

Need _Admin, Book, View_ for DELETE and POST.

Retrieve, upload or delete an attachment. *404* if file does not exist (GET).

### Future booking access
**GET /booking/\<asset_id\>** _Admin, Book, View_

**POST /booking/\<asset_id\>** _Admin, Book_

**DELETE /booking/\<booking_id\>** _Admin, Book_

Retrieve bookings for an asset (GET), add a new booking (POST), or delete a booking (DELETE). *400* if an asset if not available for deletion (DELETE). Returns an existing clashing booking if applicable instead of adding a new booking (POST).

### Check in/out a booked asset
**PUT|DELETE /book/\<asset_id\>** _Admin, Book_

Check out (PUT) or check in (DELETE) an asset. *400* if the current user does not have a booking for the asset, or it is already out (PUT), or not currently out (DELETE).
