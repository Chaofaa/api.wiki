## Create Project
create new project
* **URL** `https://api.example.com/project/create`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`    
* **Body**   
```
{
 "name": "New project",
 "status": "complete" | "incomplete",
 "published": true | false,
 "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
 "settings": {
     "model_position": "",
     "model_rotation": "",
     "model_scale": "",
     "animation_name": "",
     "animation_loop": ""
 },
 "tag": "Some tag" | null
}
```
### Response 
* **Code** `200`   
* **Headers** `Content-Type: application/json`
* **Body**   
```
{
 "success": true,
 "project": {
     "project_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "New project",
     "status": true | false,
     "publication_date": "Y-m-d H:i:s" | null,
     "identify_string": "85c3e4fac0ba4d85519978fdc3d1d9be",
     "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
     "settings": {
         "model_position": "",
         "model_rotation": "",
         "model_scale": "",
         "animation_name": "",
         "animation_loop": ""
     },
     "tag": "Some tag" | null,
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```

## Update project
update existing project
* **URL** `https://api.example.com/project/update`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`    
* **Body**   
```
{
  "project_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
  "name": "New project updated",
  "status": "complete" | "incomplete",
  "published": true | false,
  "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
  "settings": {
      "model_position": "",
      "model_rotation": "",
      "model_scale": "",
      "animation_name": "",
      "animation_loop": ""
  },
  "tag": "Some tag" | null
}
```
### Response
* **Code** `200`
* **Headers** `Content-Type: application/json`   
* **Body**   
```
{
 "success": true,
 "project": {
     "project_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
     "name": "New project updated",
     "status": true | false,
     "publication_date": "Y-m-d H:i:s" | null,
     "identify_string": "85c3e4fac0ba4d85519978fdc3d1d9be",
     "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
     "settings": {
         "model_position": "",
         "model_rotation": "",
         "model_scale": "",
         "animation_name": "",
         "animation_loop": ""
     },
     "tag": "Some tag" | null,
     "created_at": "Y-m-d H:i:s",
     "updated_at": "Y-m-d H:i:s"
 }
}
```

## Delete project
delete project
* **URL** `https://api.example.com/project/delete`
* **Method** `POST`
* **Headers**   
`Accept: application/json`   
`Content-Type: application/json`   
`Authorization: "Bearer heregoesBigToken"`    
* **Body**   
```
{
 "project_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd"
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
Return list of all user projects
* **URL** `https://api.example.com/project/list`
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
 "projects": [
     {
         "project_id": "ff5315ea-3e09-4f1f-a5a7-e04a34ed8ecd",
         "name": "New project updated",
         "status": true | false,
         "publication_date": "Y-m-d H:i:s" | null,
         "identify_string": "85c3e4fac0ba4d85519978fdc3d1d9be",
         "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
         "settings": {
             "model_position": "",
             "model_rotation": "",
             "model_scale": "",
             "animation_name": "",
             "animation_loop": ""
         },
         "tag": "Some tag" | null,
         "created_at": "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     },
     {
         "project_id": "3ff878a3-c7c5-4f9a-ac7d-5c69714424b8",
         "name": "Other my project",
         "status": true | false,
         "publication_date": "Y-m-d H:i:s" | null,
         "identify_string": "85c3e4fac0ba4d85519978fdc3d1d9be",
         "model_id": "ac84fda7-f30d-4a9d-92cf-bc16c6a65d5e" | null,
         "settings": {
             "model_position": "",
             "model_rotation": "",
             "model_scale": "",
             "animation_name": "",
             "animation_loop": ""
         },
         "tag": "Some tag" | null,
         "created_at": "Y-m-d H:i:s",
         "updated_at": "Y-m-d H:i:s"
     }
 ]
}
```