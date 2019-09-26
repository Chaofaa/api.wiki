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
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "message": "Check your email to complete registration",
 "token": "someverybigtokenhere"
}
```

## Complete Registration
Check email verification code
* **URL** `https://api.example.com/complete-register`
* **Method** `POST`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`
* **Body**  
```
{    
 "email_token": "email token....",   
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "message": "Your account now active."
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
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "message": "Token successfully unvalidated"
}
```

## Get User
Return user info
* **URL** `https://api.example.com/user/info`
* **Method** `GET`
* **Headers**  
`Accept: application/json`  
`Content-Type: application/json`  
`Authorization: "Bearer heregoesBigToken"`
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "user": {
     "user_id": "f5d84507-0426-4e74-a6b1-78dd0fb00e43",
     "first_name": "John",
     "last_name": "Doe",
     "email": "example@email.com",
     "avatar_img_url": "some link" | null,
     "group": {
         "group_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
         "name": "Free Users"
     },
     "email_verified_at": "Y-m-d H:i:s",   	
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```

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
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "user": {
     "user_id": "f5d84507-0426-4e74-a6b1-78dd0fb00e43",
     "first_name": "John",
     "last_name": "Doe",
     "email": "example@email.com",
     "avatar_img_url": "some link" | null,
     "group": {
         "group_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
         "name": "Free Users"
     },
     "email_verified_at": "Y-m-d H:i:s",   
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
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
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**
```
{
 "success": true,
 "avatar_img_url": "some link"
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
### Response 
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body** 
```
{
 "success": true
}
```