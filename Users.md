## Login User
Login user, create token for user.
* **URL** `https://api.example.com/login`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`
* **Body**  
```
{    
 "email": "test@email.com",   
 "password": "randomPassword"   
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body** 
```
{
 "success": true,
 "token": "someverybigtokenhere"
}
```
_OR_
* **Code** `422`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": false,
 "message": "Email or Password is incorect"
}
```
_OR_
* **Code** `401`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": false,
 "message": "Bad request"
}
```

## Register User
Create user & create token for user
* **URL** `https://api.example.com/register`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`
* **Body**  
```
{    
 "first_name": "John",   
 "last_name": "Doe",
 "email": "test@email.com",
 "password": "randomPassword"  
}
```

## Logout User
Logout user, unvalidate user token.
* **URL** `https://api.example.com/logout`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`

## Get User
Return user info
* **URL** `https://api.example.com/user/info`
* **Method** `GET`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`  
`Authorization: "Bearer heregoesBigToken"`

## Update User
Update user info
* **URL** `https://api.example.com/user/update`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`
* **Body**  
```
{    
 "first_name": "John",   
 "last_name": "Doe",
 "email": "test@email.com",
 "password": "randomPassword"   
}
```
## Upload Avatar
Upload avatar to user profile. If profile have avatar -> change to new.
* **URL** `https://api.example.com/user/upload-avatar`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`  
`Authorization: "Bearer heregoesBigToken"`
* **Body**  
```
{    
 "avatar": File,      
}
```
## Remove Avatar
Remove avatar from user profile.
* **URL** `https://api.example.com/user/remove-avatar`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`