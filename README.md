# ReqRes API Test Collection

## Description
This Postman collection is designed for testing the ReqRes API. It includes positive and negative scenarios for user registration, login, and CRUD operations on users (GET, PUT, PATCH, DELETE). The project demonstrates API testing skills, including response structure validation, status codes, and data verification.

## Features
- **User Registration**: positive and negative test cases
- **User Login**: check token and required fields
- **User CRUD operations**:
  - GET: retrieve single user and list of users with pagination
  - PUT/PATCH: update user data
  - DELETE: remove user and check non-existent IDs
- **Validations**:
  - Response status codes
  - Data structure and types
  - Uniqueness and correctness of values
  - Response time (<1000ms)
  - Content-Type

## Usage
1. Import the collection into Postman.
2. Set environment variables:
   - `baseUrl` — `https://reqres.in/api`
   - `apiKey` — your API key (if required)
3. Run tests in Postman.

## Project Goal
- Showcase skills in Postman and writing automated API tests.
- Demonstrate understanding of HTTP methods and their differences.