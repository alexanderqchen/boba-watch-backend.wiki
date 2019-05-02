# Introduction
**Note:** This API is not yet implemented

This is the documentation for the Boba Watch API version 1. This api exists at https://api.boba.watch/v1.

# Dashboard
## `GET /dashboard/:userId`
### Description
Gets all data for the dashboard for the user
### Response
Dashboard Object

# Drinks
## `GET /drinks/user/:userId`
### Description
Gets all drinks from user
### Request
**Note:** This request body is only necessary if the user's public profile setting is set to false
```json
{
  "accessToken": "STRING"
}
```
### Response
Array of Drink Objects

## `POST /drinks/user/:userId`
### Description
Add drink for user
### Request
```json
{
  "accessToken": "STRING",
  "drink": "DRINK OBJECT"
}
```
### Response
Drink Object that was added

## `PUT /drinks/:drinkId`
### Description
Updates drink
### Request
```json
{
  "accessToken": "STRING",
  "drink": "DRINK OBJECT"
}
```
### Response
Number of Drink Objects updated

## `DELETE /drinks/:drinkId`
### Description
Deletes drink
### Request
```json
{
  "accessToken": "STRING"
}
```
### Response
Number of Drink Objects deleted

# Users
## `POST /users/login`
### Description
Logs user in
### Request
```json
{
  "accessToken": "STRING"
}
```
**Note:** This is the response from calling the Facebook login API
### Response
```json
{
  "userId": "INTEGER"
}
```

## `GET /users/:userId`
### Description
Gets user's information
### Request
```json
{
  "accessToken": "STRING"
}
```
### Response
User Object

## `PUT /users/:userId`
### Description
Updates user's information
### Request
```json
{
  "accessToken": "STRING",
  "user": "USER OBJECT"
}
```
### Response
Number of User Objects updated

## `DELETE /users/userId`
### Description
Deletes user
### Request
```json
{
  "accessToken": "STRING"
}
```
### Response
Number of User Objects deleted

## `GET /users/public/:userId`
### Description
Gets user's public profile setting
### Response
```json
{
  "public": "BOOLEAN"
}
``` 

## `PUT /users/public/:userId`
### Description
Update user's public profile setting
### Request
```json
{
  "accessToken": "STRING",
  "public": "BOOLEAN"
}
```
### Response
Number of User Objects updated


