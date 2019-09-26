## Create Model
create new model
* **URL** `https://api.example.com/model/create`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`   
* **Body**   
```
{
 "name": "Test model",
 "file": File,
 "preview_img": File
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
 "model": {
     "model_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "Test model",
     "file_url": "some link" | null,
     "preview_img_url": "some link" | null,
     "created_at: "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```
## Update Model
update existing model
* **URL** `https://api.example.com/model/update`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`   
* **Body**   
```
{
 "model_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
 "name": "Test model",
 "file": File,
 "preview_img": File
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
 "model": {
     "model_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "Test model",
     "file_url": "some link" | null,
     "preview_img_url": "some link" | null,
     "created_at: "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```
## Delete Model
Delete model
* **URL** `https://api.example.com/model/delete`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`   
* **Body**
```
{
 "model_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd"
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true
}
```

## Get List
Return list of all user models
* **URL** `https://api.example.com/model/list`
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
 "models": [
     {
         "model_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
         "name": "Test model",
         "file_url": "some link" | null,
         "preview_img_url": "some link" | null,
         "created_at: "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     },
     {
         "model_id": "3ff878a3-c7c5-4f9a-ac7d-5c69714424b8",
         "name": "Test model",
         "file_url": "some link" | null,
         "preview_img_url": "some link" | null,
         "created_at: "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     }
 ]
}
```