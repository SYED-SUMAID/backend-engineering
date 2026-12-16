# Middleware

## Introduction

Middleware is an important part of backend development. It acts as a layer between an incoming client request and the application's main logic.

Whenever a client sends an HTTP request to a backend server, middleware can process that request before it reaches the actual API endpoint. It can also process the response before sending it back to the client.

Middleware helps developers handle common tasks such as authentication, logging, security checks, request validation and error handling without repeating the same code in every API endpoint.

## What Does Middleware Do?

Middleware performs different operations during the request-response cycle.

Some common responsibilities include:

- **Authentication:** Checks whether a user is logged in or has provided a valid token.
- **Logging:** Records information about incoming requests, such as the HTTP method and requested URL.
- **Request Validation:** Checks whether incoming data follows the required format.
- **Security:** Helps manage security-related tasks such as CORS configuration and security headers.
- **Error Handling:** Helps catch and manage errors that occur during request processing.
- **Rate Limiting:** Controls how many requests a client can make within a specific period.

## How Does Middleware Work?

Middleware works through a sequence of functions called a middleware pipeline.

When a client sends a request, it passes through the configured middleware layers before reaching the API endpoint.

After the endpoint processes the request, a response is generated and returned through the middleware layers to the client.

The general flow looks like this:

```text
          CLIENT
             |
             | HTTP Request
             v
        MIDDLEWARE 1
        (Request Logging)
             |
             v
        MIDDLEWARE 2
        (Authentication)
             |
             v
        MIDDLEWARE 3
        (Request Validation)
             |
             v
         API ROUTE
             |
             v
       BUSINESS LOGIC
             |
             v
          DATABASE
             |
             v
        API RESPONSE
             |
             v
          CLIENT
```

Each middleware performs its assigned task and passes control to the next stage if processing can continue.

Some middleware can also stop the request and return an error response. For example, if authentication fails, the request may be rejected before reaching the API endpoint.

## Types of Middleware

Middleware can be used for different purposes depending on the application's requirements.

**1. Authentication Middleware**

Checks whether a user has provided valid authentication credentials, such as a JWT token, before accessing protected API endpoints.

**2. Logging Middleware**

Records information about incoming requests and outgoing responses. It helps developers monitor application activity and troubleshoot problems.

**3. Error-Handling Middleware**

Handles errors that occur during request processing and returns appropriate error responses.

**4. CORS Middleware**

Controls which external origins are allowed to access an API through browser-based requests.

**5. Rate-Limiting Middleware**

Restricts the number of requests a client can send within a specific time period. It helps protect APIs from excessive traffic.

**6. Request Validation Middleware**

Checks incoming request data to make sure it follows the expected format before further processing.

## Middleware Example Using FastAPI

The following example shows how middleware can track the time taken to process an HTTP request.

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def request_timer(request: Request, call_next):

    start_time = time.perf_counter()

    response = await call_next(request)

    process_time = time.perf_counter() - start_time

    response.headers["X-Process-Time"] = str(process_time)

    return response


@app.get("/")
def home():
    return {"message": "Welcome to Backend Engineering"}
```

**How this code works:**

- `@app.middleware("http")` registers an HTTP middleware function.
- `request` contains information about the incoming HTTP request.
- `time.perf_counter()` records the starting time.
- `call_next(request)` passes the request to the next stage of the application.
- `process_time` calculates how long the request took to process.
- `response.headers` adds the processing time to the HTTP response.
- `return response` sends the response back to the client.

For example, the response will contain a header similar to:

```text
X-Process-Time: 0.0025
```

The actual value depends on the time taken to process the request.

## Why Is Middleware Important?

Middleware makes backend applications easier to manage and maintain.

Some important benefits include:

- **Code Reusability:** Common operations can be written once and reused across multiple API endpoints.
- **Better Security:** Authentication and security checks can be handled before requests reach protected routes.
- **Easy Monitoring:** Logging middleware helps developers track application activity.
- **Centralized Processing:** Common request and response operations can be managed in one place.
- **Better Maintainability:** Developers can update middleware logic without changing every API endpoint.

## Important Things to Remember

- Middleware runs during the HTTP request-response cycle.
- It can process both incoming requests and outgoing responses.
- Multiple middleware functions can be used in one application.
- Middleware execution order matters.
- Middleware can pass control to the next stage or stop further processing.
- Different backend frameworks implement middleware differently.

## Conclusion

Middleware acts as an intermediate layer between client requests and backend application logic.

It helps developers handle common operations such as authentication, logging, security and request processing in a reusable way.

Instead of writing the same logic inside every API endpoint, middleware allows developers to manage these operations centrally.

It is an important concept for building secure, organized and maintainable backend applications.

## References

- [FastAPI – Middleware](https://fastapi.tiangolo.com/tutorial/middleware/)
- [Express.js – Using Middleware](https://expressjs.com/guide/using-middleware/)