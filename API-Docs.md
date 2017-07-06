Welcome to the corkboard wiki!

# API Docs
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
Code: 200
Data: 
{ itemList:
  { id: [uuid],
    title: [string],
    category: [int],   (assign constants)
    description: [string],
    price: [??],  //whatever v-money gives us
    user_id: [int],       
    user_firstname: [string],
    User_lastname: [string],
    date_posted: [date],
    sale_status: [string] },
   {...}, {...}
}
### Error Response
401 UNAUTHORIZED
404 Not Found
422 Unprocessable Entry
### Notes
 
Determining which items are rendered at the top of the page should be done in the front end or at the back end?
 
Image Storage needs to be eventually figured out
 

 
## Get Item
### URL
/api/items/:id
### METHOD
GET
### URL Params
:id
### Data Params
None
### Success Response
Code: 200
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
401 UNAUTHORIZED
404: Not Found
### Notes
Is there a case where we will need to be able to query by item name, or will it always be by seller or item id? I think it’s best to stick with id’s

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
Code: 401 UNAUTHORIZED
Code: 400 bad request
Code: 404 Not Found
### Notes
Best practices for deleting:
Should we immediately remove the information from the DB? What sort of problems could arise after a transaction that we would want to have the entry info in order to resolve?
 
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
401 UNAUTHORIZED 400 BAD REQUEST 404 NOT FOUND 403 FORBIDDEN
### Notes
One or more items need to be passed for database call to be needed. 
 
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
Code: 200 Success! Or (201 Created)
Data: none (or can we return the new “item” and add it to the list to be rendered here?)
### Error Response
Code: 404 Not Found
Code: 415 unsupported media type
Code: 400 bad request
 
### Notes
 

## Title
RegisterUser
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
201: Created
### Error Response
401 UNAUTHORIZED
400: bad request
### Notes
 
 

## Title
GetUsers
### URL
api/users/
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
401 UNAUTHORIZED 500 INTERNAL SERVER ERROR
 
 
## Title
GetUser
### URL
api/users/:id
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
401 UNAUTHORIZED
Notes
Should we include a user directory?
 
 
## Title
UpdateUser
### URL
api/users/edit/:id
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
401 UNAUTHORIZED 404 NOT FOUND 403 FORBIDDEN
### Notes

## Title
DeleteUser
### URL
api/users/delete/:id
### METHOD
DELETE
### URL Params
:id
### Data Params
none
### Success Response
Code: 200 OK
### Error Response
401 UNAUTHORIZED 404 NOT FOUND 403 FORBIDDEN
Notes
Should we include a user directory?
