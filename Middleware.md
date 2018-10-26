Prion API includes 5 middleware options.

### external
Routes available to all valid api tokens.

### external_user
Route available to all valid api tokens with a user logged in.

### internal
Routes available to all api tokens where api_credentials.internal = 1.

### internal_user
Routes available to all api tokens where api_credentials.internal = 1 and a valid user is logged in.

### admin
Routes available to all api tokens where api_credentials.internal = 1 and a valid user is logged in and the user is an admin user.