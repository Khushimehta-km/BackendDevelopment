# Data Model Validation using MongoDB and Mongoose

## Aim
To implement data model validation in MongoDB using Mongoose in a Node.js application.

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Description
Mongoose provides schema-based validation to ensure that only valid data is stored in the MongoDB database.

In this experiment, a Student Schema is created with validation rules for name, email, and age. An Express POST API is used to insert student records into MongoDB.

## Implementation

### 1. MongoDB Connection
Connected the Node.js application to MongoDB using Mongoose.

```javascript
mongoose.connect("mongodb://127.0.0.1:27017/studentDB");
```

### 2. Student Schema with Validation

The Student Schema contains the following fields:

| Field | Validation |
|---|---|
| name | Required, minimum 1 and maximum 100 characters |
| email | Required, unique, valid email format |
| age | Minimum 17 and maximum 30 |

### 3. Mongoose Validation Properties

- `required`: Ensures that a field is provided.
- `minlength`: Specifies minimum string length.
- `maxlength`: Specifies maximum string length.
- `match`: Validates a string using a regular expression.
- `min`: Specifies minimum numeric value.
- `max`: Specifies maximum numeric value.
- `unique`: Creates a uniqueness constraint through a MongoDB index.

### 4. API Endpoint

**POST** `/students`

URL:
```text
http://localhost:3000/students
```

Sample Request Body:

```json
{
    "name": "Rahul",
    "email": "rahul@example.com",
    "age": 20
}
```

Expected Response: Student record is successfully created and stored in MongoDB.

## Testing Validation

The following test cases were performed:

| Test Case | Expected Result |
|---|---|
| Valid student data | Record successfully inserted |
| Missing name | Name is required error |
| Invalid email | Invalid email format error |
| Age below 17 | Minimum age validation error |
| Age above 30 | Maximum age validation error |

Invalid data is rejected, and an error response is returned.

## Execution Steps

1. Initialize the Node.js project using `npm init -y`.
2. Install dependencies using `npm install express mongoose`.
3. Start MongoDB.
4. Run the application using `node server.js`.
5. Test the POST API using Postman.

## Conclusion

Successfully implemented data model validation using Mongoose and MongoDB. Learned how to define schemas, apply validation rules, connect Node.js with MongoDB, and prevent invalid data from being stored in the database.
