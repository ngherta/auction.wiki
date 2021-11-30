- [Register](#register) : `POST /singup`
- [Login](#login) : `POST /singin`
- [Create new auction event](#create-new-auction-event) : `POST /api/auction`
- [User](#crud-for-user-apiusers) : `CRUD REST Api`


# Register

Used to register new User.

**URL** : `/signup/`

**Method** : `POST`

**Auth required** : NO

**Data constraints**

```json
{
    "email": "[valid email address]",
    "password": "[password in plain text]",
    "firstName": "[valid first name]",
    "lastName": "[valid last name]",
}
```

**Data example**

```json
{
    "email": "user@lot.com",
    "password": "azsxdc123",
    "firstName": "Evghenii",
    "lastName": "Ivanov"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
        "User has successfully registered."
}
```

## Error Response

**Condition** : If 'username' or 'password' already in use.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "non_field_errors": [
        "Unable to register with provided credentials."
    ]
}
```

***


# Login

Used to collect a Token for a registered User.

**URL** : `/signin/`

**Method** : `POST`

**Auth required** : NO

**Data constraints**

```json
{
    "email": "[valid email address]",
    "password": "[password in plain text]"
}
```

**Data example**

```json
{
    "email": "user@lot.com",
    "password": "azsxdc123"
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "token" : "93144b288eb1fdccbe46d6fc0f241a51766ecd3d",
    "type"  : "Bearer",
    "userDto" : 
    {
         "id" : "1",
         "firstName" : "Evghenii",
         "lastName" : "Ivanov",
         "email" : "user@lot.md",
         "roles" : 
         {
             "name" : "USER"
         }
    }
}
```

## Error Response

**Condition** : If 'email' and 'password' combination is wrong.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
        "message" : "Unable to register with provided credentials."
}
```

# Create new auction event

Used to create new auction event.

**URL** : `/api/auction/`

**Method** : `POST`

**Auth required** : YES

**Data constraints**

```json
{
    "title": "product title",
    "description": "description of product",
    "auctionType": "one of 2 types (CHARITY or COMMERCIAL)",
    "auctionStatus": "status of auction",
    "startPrice": "start price of auction",
    "finishPrice": "finish price of auction",
    "userId": "ID of user who creates auction",
    "startDate": "starting date",
    "finishDate": "finishing date",
    "charityPercent": "percent for charity",
    "images": "list of images"
}
```

**Data example**

```json
{
    "title": "Kärcher WET AND DRY VACUUM CLEANER WD 4",
    "description": "The Kärcher WD 4 Wet & Dry vacuum cleaner makes light work of the toughest cleaning 
                    jobs, for the car, garage and garden. The WD 4 is super-powerful with a power consumption
                    of just 1,000 watts and a robust 20L plastic container. ",
    "auctionType": "COMMERCIAL",
    "auctionStatus": "ACTIVE",
    "startPrice": "50",
    "finishPrice": "10000",
    "userId": "12342",
    "startDate": "2012-04-23T18:25:43.511Z",
    "finishDate": "2012-04-23T18:25:43.511Z",
    "charityPercent": "0",
    "images": 
    {
         "url" : "https://s1.kaercher-media.com/products/13481500/main/1/d0.jpg" 
    }
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "title": "Kärcher WET AND DRY VACUUM CLEANER WD 4",
    "description": "The Kärcher WD 4 Wet & Dry vacuum cleaner makes light work of the toughest cleaning 
                    jobs, for the car, garage and garden. The WD 4 is super-powerful with a power consumption
                    of just 1,000 watts and a robust 20L plastic container. ",
    "auctionType": "COMMERCIAL",
    "auctionStatus": "ACTIVE",
    "startPrice": "50",
    "finishPrice": "10000",
    "userId": "12342",
    "startDate": "2021-04-23T18:25:43.511Z",
    "finishDate": "2021-04-23T18:25:43.511Z",
    "charityPercent": "0",
    "images": 
    {
         "url" : "https://s1.kaercher-media.com/products/13481500/main/1/d0.jpg" ​
   ​ },
    "genDate": "2021-04-23T18:25:43.511Z",
}
```

## Error Response

**Condition** : If start price is null.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
        "message" : "Start price could not be null."
}
```


# CRUD for User ("/api/users)
| Endpoint  | Method |  Security| Parameters | Response status| Response body |
| -------- | ------------- | ------------- | ------------- | ------------- | ------------- |
|  `/`  | `GET`  | Private |     | 200  |  Page with users  |
|  `/id`  | `GET`  | Private |  Path: "id"   | 200  |  Page of user  |
|  `/`  | `POST`  | Public |  Body: {email, password, firstName, lastName}   | 200  |  {email, firstName, lastName, token}  |
|  `/{id}`  | `PUT`  | Private | Path: "id", Body: {email, password, firstName, lastName}   | 200  |  {email, firstName, lastName}  |
|  `/{id}`  | `DELETE`  | Private |  Path: "id"   | 200  |  "User deleted!"  |




