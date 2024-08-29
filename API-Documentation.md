# API Documentation

## Endpoints

### Authentication

#### Register a new user
POST /auth/register

**Request Body:**
```json
{
  "username": "string",
  "email": "string",
  "password": "string"
}

```

**Response:**

```json
{
  "message": "User registered successfully",
  "user": {
    "id": "string",
    "username": "string",
    "email": "string"
  }
}
```

#### Login
POST /auth/login

**Request Body:**
```json
{
  "email": "string",
  "password": "string"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "token": "string"
}
```

### Beverages

#### Get all beverages
GET /beverages

**Response:**
```json
[
  {
    "id": "string",
    "name": "string",
    "abv": "number",
    "ounces": "number",
    "upc_code": "string",
    "flavors": "string",
    "calories": "number",
    "ethanol": "number",
    "fat": "number",
    "carb": "number",
    "sugar": "number",
    "added_sugar": "number",
    "protein": "number",
    "creator_id": "string"
  }
]
```

#### Create a new beverage
POST /beverages

**Request Body:**
```json
{
  "verified": "boolean",
  "name": "string",
  "abv": "number",
  "ounces": "number",
  "upc_code": "string",
  "flavors": "string",
  "calories": "number",
  "ethanol": "number",
  "fat": "number",
  "carb": "number",
  "sugar": "number",
  "added_sugar": "number",
  "protein": "number",
  "creator_id": "string"
}
```

**Response:**
```json
{
  "id": "string",
  "verified": "boolean",
  "name": "string",
  "abv": "number",
  "ounces": "number",
  "upc_code": "string",
  "flavors": "string",
  "calories": "number",
  "ethanol": "number",
  "fat": "number",
  "carb": "number",
  "sugar": "number",
  "added_sugar": "number",
  "protein": "number",
  "creator_id": "string"
}

```

### Garnishes

#### Get all garnishes
GET /garnishes

**Response:**
```json
[
  {
    "id": "string",
    "name": "string",
    "type": "string"
  }
]
```

#### Create a new garnish
POST /garnishes

**Request Body:**
```json
{
  "name": "string",
  "type": "string"
}
```

**Response:**
```json
{
  "id": "string",
  "name": "string",
  "type": "string"
}
```

### Cocktails

#### Get all cocktails

GET /cocktails

**Response:**
```json
[
  {
    "id": "string",
    "name": "string",
    "ingredients": "string",
    "instructions": "string",
    "creator_id": "string"
  }
]

```

#### Create a new cocktail
POST /cocktails

**Request Body:**
```json
{
  "name": "string",
  "ingredients": "string",
  "instructions": "string",
  "creator_id": "string"
}
```

**Response:**
```json
{
  "id": "string",
  "name": "string",
  "ingredients": "string",
  "instructions": "string",
  "creator_id": "string"
}
```

## Error Responses

### Common Error Responses
- 400 Bad Request: The request could not be understood or was missing required parameters.
- 401 Unauthorized: Authentication failed or user does not have permissions for the requested operation.
- 404 Not Found: The requested resource could not be found.
- 500 Internal Server Error: An error occurred on the server.

## Notes
- All endpoints require authentication unless otherwise specified.
- Ensure to replace placeholder values with actual data when making requests.