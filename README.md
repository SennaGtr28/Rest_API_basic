# Rest_API_basic
Here is a comprehensive overview of Postman, structured in Markdown format so you can directly copy and paste it into your GitHub documentation or `README.md`.

---

# Postman & REST API Fundamentals

## What is Postman?

**Postman** is an API (Application Programming Interface) platform that allows developers to design, build, test, and iterate APIs. It provides an intuitive Graphical User Interface (GUI) to send HTTP requests to servers, inspect responses, automate test suites, and generate documentation.

### Key Concepts in Postman

* **Workspaces:** Environments to organize your API projects and collaborate with team members.
* **Collections:** Folders used to group related API requests together for easier management and automated execution.
* **Environment & Variables:** Dynamic key-value pairs (e.g., `{{$randomFullName}}` or `{{baseUrl}}`) that allow you to reuse values across requests without hardcoding them.
* **Request Tab:** The central panel where you specify the HTTP Method (**GET**, **POST**, **PUT**, **DELETE**, etc.), URL, Headers, Parameters, and Request Body.
* **Response Panel:** Displays the HTTP Status Code (e.g., `200 OK`, `201 Created`), Response Time, Response Size, and the payload (JSON, HTML, XML).

---

## Core HTTP Methods (CRUD Operations)

Based on Postman's [REST API Fundamentals Guide](https://www.youtube.com/watch?v=PfujVETI-i4) [[00:08](https://www.youtube.com/watch?v=PfujVETI-i4&t=8)], REST APIs use standard HTTP methods to perform operations on resources.

### 1. GET (Read / Retrieve Data) [[01:24](https://www.youtube.com/watch?v=PfujVETI-i4&t=84)]

Retrieves data from a server. It does not modify or create data on the backend.

* **Purpose:** Fetch a list of resources or a specific resource.
* **Success Status Code:** `200 OK` [[01:48](https://www.youtube.com/watch?v=PfujVETI-i4&t=108)]

#### Example: Get All Resources

* **Method:** `GET`
* **URL:** `[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)`

#### Example: Get Single Resource with Query Parameters / Path Variables [[02:05](https://www.youtube.com/watch?v=PfujVETI-i4&t=125)]

* **Method:** `GET`
* **URL:** `[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)`

---

### 2. POST (Create Data) [[02:26](https://www.youtube.com/watch?v=PfujVETI-i4&t=146)]

Sends data to a server to create a new resource.

* **Purpose:** Add a new record to the database.
* **Success Status Code:** `201 Created` [[02:59](https://www.youtube.com/watch?v=PfujVETI-i4&t=179)]
* **Headers:** `Content-Type: application/json`

#### Example Request Body (JSON) [[02:51](https://www.youtube.com/watch?v=PfujVETI-i4&t=171)]:

```json
{
  "title": "Learning Postman",
  "body": "Postman simplifies API testing and development.",
  "userId": 1,
  "name": "{{$randomFullName}}"
}

```

* **URL:** `[https://jsonplaceholder.typicode.com/posts](https://jsonplaceholder.typicode.com/posts)`

---

### 3. PUT (Update / Replace Data) [[03:08](https://www.youtube.com/watch?v=PfujVETI-i4&t=188)]

Replaces an existing resource completely with new updated data [[03:16](https://www.youtube.com/watch?v=PfujVETI-i4&t=196)].

* **Purpose:** Update/Overwrite an existing record by its unique identifier (ID).
* **Success Status Code:** `200 OK`
* **Path Parameter:** Includes the resource ID in the URL (e.g., `/posts/1`) [[03:46](https://www.youtube.com/watch?v=PfujVETI-i4&t=226)].

#### Example Request Body (JSON) [[03:46](https://www.youtube.com/watch?v=PfujVETI-i4&t=226)]:

```json
{
  "id": 1,
  "title": "Updated Title - Postman Masterclass",
  "body": "Updated content body for resource 1.",
  "userId": 1
}

```

* **URL:** `[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)`

---

### 4. DELETE (Remove Data) [[04:05](https://www.youtube.com/watch?v=PfujVETI-i4&t=245)]

Removes a specific resource from the server [[04:05](https://www.youtube.com/watch?v=PfujVETI-i4&t=245)].

* **Purpose:** Delete a record permanently.
* **Success Status Code:** `200 OK` or `204 No Content`
* **Path Parameter:** Includes the target resource ID in the URL [[04:12](https://www.youtube.com/watch?v=PfujVETI-i4&t=252)].

#### Example:

* **Method:** `DELETE`
* **URL:** `[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)`

---

## Summary of Common HTTP Status Codes

| Status Code | Meaning | Typical HTTP Method |
| --- | --- | --- |
| **200 OK** | Request succeeded and data returned [[01:48](https://www.youtube.com/watch?v=PfujVETI-i4&t=108)] | GET, PUT, DELETE |
| **201 Created** | New resource created successfully [[02:59](https://www.youtube.com/watch?v=PfujVETI-i4&t=179)] | POST |
| **400 Bad Request** | Invalid syntax or malformed payload | GET, POST, PUT |
| **404 Not Found** | Endpoint or resource ID does not exist | Any Method |
| **500 Internal Server Error** | Backend or server processing error | Any Method |
|  |  |  |
|  |  |  |
