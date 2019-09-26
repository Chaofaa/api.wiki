## Create Marker
create new marker
* **URL** `https://api.example.com/marker/create`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`     
`Authorization: "Bearer heregoesBigToken"`   
* **Body**   
```
{
 "name": "Test marker",
 "image": File,
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
 "marker": {
     "marker_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "Test marker",
     "project_id": 12 | null,
     "image_url": "some url" | null,
     "pattern_url": "some url" | null,
     "pattern_ratio": "4:3" | null,
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```

## Update Marker
update existing marker
* **URL** `https://api.example.com/marker/update`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`     
`Authorization: "Bearer heregoesBigToken"`   
* **Body**   
```
{
 "marker_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
 "name": "Test marker",
 "image": File,
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
 "marker": {
     "marker_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "Test marker",
     "project_id": 12 | null,
     "image_url": "some url" | null,
     "pattern_url": "some url" | null,
     "pattern_ratio": "4:3" | null,
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```

## Delete Marker
Delete marker
* **URL** `https://api.example.com/marker/delete`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`     
`Authorization: "Bearer heregoesBigToken"`  
* **Body**   
```
{
 "marker_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd"
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
}
```   

## Get List
* **URL** `https://api.example.com/marker/list`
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
 "markers": [
     {
         "marker_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
         "name": "Test marker",
         "project_id": 12 | null,
         "image_url": "some url" | null,
         "pattern_url": "some url" | null,
         "pattern_ratio": "4:3" | null,
         "created_at": "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     },
     {
         "marker_id": "3ff878a3-c7c5-4f9a-ac7d-5c69714424b8",
         "name": "Other test marker",
         "project_id": 10 | null,
         "image_url": "some url" | null,
         "pattern_url": "some url" | null,
         "pattern_ratio": "4:3" | null,
         "created_at": "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     } 
 ]
}
```