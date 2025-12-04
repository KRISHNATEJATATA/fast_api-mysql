# User API Documentation

Manage users with Create, Read, Update, and Delete operations.

---

## **Base URL**
https://api.example.com


---

## **Endpoints**

### **1. Get All Users**
**GET** `/users`  

Retrieve a list of all users.

**Response: 200 OK**

```json
[
    {
        "id": 1,
        "name": "Teja",
        "email": "teja@example.com"
    },
    {
        "id": 2,
        "name": "John Doe",
        "email": "john@example.com"
    }
]
```
### **2. Get User by ID**
**GET** `/users/{user_id}`

Retrieve a single user by their ID.


**Response: 200 OK**

```json
{
  "id": 1,
  "name": "Teja",
  "email": "teja@example.com"
}
```
__<font color="red">Error Response: 404 Not Found</font>__

```json

{
  "message": "User not found"
}
```
### **3. Create New User**
**POST** `/users`

Create a new user.

**Request Body:**

```json

{
  "name": "Teja",
  "email": "teja@example.com"
}

```
**Response: 201 Created**
```json
{
  "id": 1,
  "name": "Teja",
  "email": "teja@example.com"
}
```
### **4. Update User**
**PUT** `/users/{user_id}`

Update an existing user by ID.

**Request Body:**

```json

{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

**Response: 200 OK**

```json

{
  "id": 1,
  "name": "Updated Name",
  "email": "updated@example.com"
}
```
__<font color="red">Error Response: 404 Not Found</font>__

```json
{
  "message": "User not found"
}
```
### **5. Delete User**
**DELETE** `/users/{user_id}`

Delete a user by ID.
**Response: 200 OK**

```json

{
  "message": "User deleted"
}
```
__<font color="red">Error Response: 404 Not Found</font>__

```json

{
  "message": "User not found"
}
```