# Account
## Register Account
Creates a new account with the username and password and is sent through json.\
Route: `/api/register`\
Method Request: `POST`
```json
{
   "username": "[username]",
   "password": "[password]"
}
```
## Login
Creates a session cookie and saves it on the users browser.\
Route: `/api/login`\
Method Request: `POST`
```json
{
   "username": "[username]",
   "password": "[password]"
}
```
## Verify
Verifies the user session cookies.\
Route: `/api/verify`\
Method Request: `GET`\
Doesn't require any json data
## Logout
Removes the session cookie from the users broswer.\
Route: `/api/logout`\
Method Request: `GET`\
Doesn't require any json data
## Change Password
Changes the password of the user and logs out the user. This requires a fresh login.\
Route: `/api/change-password`\
Method Request: `POST`
```json
{
   "username": "[username]",
   "password": "[password]"
}
```
# Process
## Upload Images

## Get a Image

## Get all images

