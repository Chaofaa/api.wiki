## Login User
Login user, create token for user.
* **URL** `https://api.example.com/login`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`
* **Body**  
`{    
 "email": "test@email.com",   
 "password": "randomPassword"   
}`

## Register User
Create user & create token for user
* **URL** `https://api.example.com/register`

## Logout User
Logout user, unvalidate user token.
* **URL** `https://api.example.com/logout`

## Get User
Return user info
* **URL** `https://api.example.com/user/info`

## Update User
Update user info
* **URL** `https://api.example.com/user/update`