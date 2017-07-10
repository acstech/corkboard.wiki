Welcome to the corkboard wiki!

# API Docs

## New Item
### URL
/api/items/new
### METHOD
POST
### URL Params
none
### Data Params
{ 
   item: { 
           title: [string],
           category: [int],
           description: [string],
           price: [double],
           }
}
           
image: [jpg, png,...], ???
### Success Response
Code: 201 CREATED
Data: none (or can we return the new “item” and add it to the list to be rendered here?)
### Error Response

Code: 400 BAD REQUEST

Code: 404 NOT FOUND

Code: 415 UNSUPPORTED MEDIA TYPE
 
### Notes
 

## Get Items
### URL
/api/items
### METHOD
GET
### URL Params
none
### Data Params
none
### Success Response
Code: 200 OK
- { itemList:
-  { id: [uuid],
-    title: [string],
-    category: [int],   (assign constants)
-    description: [string],
-    price: [??],  //whatever v-money gives us
-    user_id: [int],       
-    user_firstname: [string],
-    User_lastname: [string],
-    date_posted: [date],
-    sale_status: [string] },
-   {...}, {...}
- }
### Error Response
Code: 204 NO CONTENT

Code: 401 UNAUTHORIZED 
### Notes
 
## Get Item By Id
### URL
/api/items/:id
### METHOD
GET
### URL Params
:id 
### Data Params
none
### Success Response
Code: 200 OK
-  { id: [uuid],
-    title: [string],
-    category: [int],   (assign constants)
-    description: [string],
-    price: [??],  //whatever v-money gives us
-    user_id: [int],       
-    user_firstname: [string],
-    User_lastname: [string],
-    date_posted: [date],
-    sale_status: [string] },
-   {...}, {...}
### Error Response
Code: 204 NO CONTENT

Code: 401 UNAUTHORIZED

Code: 404 NOT FOUND

Code: 422 BAD ENTRY
### Notes
 
## Get Items By Category
### URL
/api/category/:key
### METHOD
GET
### URL Params
:key
## Data Params
None
### Success Response
Code: 200 OK
{   id: [uuid],
    title: [string],
    category: [int],   (assign constants)
    description: [string],
    price: [double],
    primary_pic: [?],
    user_id: [int],       
    user_firstname: [string]
    date_posted: [date],
    sale_status: [string]
}
 
### Error Response
Code: 204 NO CONTENT

Code: 401 UNAUTHORIZED

Code: 404: NOT FOUND
### Notes


## Delete Item
### URL
/api/items/delete/:id
### METHOD
DELETE
### URL Params
:id
### Data Params
None
### Success Response
Code: 200 Success
### Error Response
Code: 400 BAD REQUEST

Code: 401 UNAUTHORIZED

Code: 403 FORBIDDEN

Code: 404 NOT FOUND
### Notes

 
## Edit Item
### URL
/api/items/edit/:id
### METHOD
PUT
### URL Params
:id
### Data Params
{ 
   item: { 
           title: [string], 
           category: [int],
           description: [string],
           price: [double],
           }
}
 
### Success Response
Code: 201 Created
 
### Error Response
401 UNAUTHORIZED 

400 BAD REQUEST 

404 NOT FOUND 

403 FORBIDDEN
### Notes


## Register User
### URL
/api/users/register
### METHOD
POST
### URL Params
none
### Data Params
{
          Email: [string],
          password:[string],
          confirm:[string],
          siteId:[string]   (8-4-4-4-12)
}
  
### Success Response
201: CREATED
### Error Response
400 BAD REQUEST

401 UNAUTHORIZED
### Notes
 
## Authenticate
### URL
/api/users/auth 
### METHOD
POST
### URL Params
none
### Data Params
{
   Email: [string],
   password: [string],
   siteId: [string] (8-4-4-4-12)

} 

### Success Response
Code: 
Data:
### Error Response

## Get Users
### URL
/api/users/
### METHOD
GET
### URL Params
none
### Data Params
none
### Success Response
Code: 200 OK
Data:
{
  userList:
          {
             Email:[],
             Firstname:[],
             Lastname:[],
             Phone:[],
             Items:[],
           }

}
### Error Response
Code: 401 UNAUTHORIZED 

Code: 500 INTERNAL SERVER ERROR
 
 
## Get User
### URL
/api/users/:id
### METHOD
GET
### URL Params
:id
### Data Params
none
### Success Response
Code: 200 OK
Data:
{
     Email:[],
     Firstname:[],
     Lastname:[],
     Phone:[],
     Items:[]
}
### Error Response
Code: 400 BAD REQUEST

Code: 401 UNAUTHORIZED
 
 
## Update User
### URL
/api/users/edit/:id
### METHOD
PUT
### URL Params
:id
### Data Params
{
     Email:[],
     Firstname:[],
     Lastname:[],
     Phone:[],
}
### Success Response
Code: 200 OK
### Error Response
Code: 401 UNAUTHORIZED

Code: 404 NOT FOUND

Code: 403 FORBIDDEN
### Notes

## Delete User
### URL
/api/users/delete/:id
### METHOD
DELETE
### URL Params
:id
### Data Params
none
### Success Response
Code: 200 OK
### Error Response
Code: 401 UNAUTHORIZED 

Code: 404 NOT FOUND 

Code: 403 FORBIDDEN


## Search User
### URL
/api/search/:key
### METHOD
GET
### URL Params
:key  
### Data Params
none
### Success Response
Code: 200 OK
{
     Email:[],
     Firstname:[],
     Lastname:[],
     Phone:[],
}

### Error Response
Code: 401 UNAUTHORIZED

Code: 404 NOT FOUND

Code: 422 BAD ENTRY
### Notes

## NewImageURL
### URL
/api/images/new
### METHOD
POST
### URL Params
None
### Data Params
{
checksum: string,
extension: string
}
### Success Response
Code: 200 Success
{
picid: string,
url: string
}
### Notes
Checksum is an MD5 hash of the image file you wish to upload. 
Extension is the file extension of the file you wish to upload ("jpg", "png", etc)
Once you have obtained the presigned URL for the image you wish to upload, make a put request to the URL with the file in the request Body
