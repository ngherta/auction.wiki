- [Register](#register) : `POST /singup`
- [Login](#login) : `POST /singin`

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

**Condition** : If 'username' and 'password' combination is wrong.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
    "non_field_errors": [
        "Unable to login with provided credentials."
    ]
}
```
