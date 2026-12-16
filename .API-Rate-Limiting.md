# API Rate Limiting

## Introduction

API rate limiting is a technique used to control the number of requests a client can send to an API within a specific period.

It helps prevent excessive API usage and protects backend servers from unnecessary traffic.

For example, an application may allow a user to make 100 API requests per minute. If the user exceeds this limit, additional requests may be temporarily rejected.

Rate limiting is commonly used in public APIs, authentication systems and web applications to maintain performance and availability.

## Why Is Rate Limiting Important?

- **Prevents Abuse:** Restricts excessive requests from a single client.
- **Server Protection:** Prevents backend servers from being overloaded.
- **Fair Usage:** Ensures that resources are shared fairly among users.
- **API Security:** Helps reduce certain automated attacks, such as brute-force login attempts.
- **Performance:** Helps maintain application responsiveness during periods of high traffic.

## How Does Rate Limiting Work?

Rate limiting generally follows a simple process:

1. A client sends a request to the API.
2. The backend identifies the client using an IP address, API key or user ID.
3. The rate limiter checks how many requests the client has already made.
4. If the client is within the allowed limit, the request is processed.
5. If the limit is exceeded, the server rejects the request and returns an appropriate HTTP status code.

### Example

Suppose an API has the following limit:

```text
Maximum Requests: 100
Time Period: 1 Minute
```

A client can make up to 100 requests within that period.

If the client sends the 101st request before the limit resets, the API can reject it.

## HTTP Status Code Used

The HTTP status code commonly used when a client exceeds the allowed request limit is:

**429 – Too Many Requests**

Example response:

```json
{
    "detail": "Rate limit exceeded. Try again later."
}
```

A server may also include a `Retry-After` header to indicate how long the client should wait before trying again.

## Common Rate Limiting Algorithms

There are several methods used to control API request limits.

**1. Fixed Window Counter**

Allows a specific number of requests within a fixed time period.

For example, an API may allow 100 requests per minute. The counter resets at the beginning of the next minute.

**2. Sliding Window**

Tracks requests over a continuously moving time period rather than resetting only at fixed intervals.

It provides smoother request limiting and avoids sudden traffic spikes at fixed-window boundaries.

**3. Token Bucket**

A bucket contains tokens, and each API request consumes one token.

New tokens are added at a fixed rate. If no tokens are available, additional requests are rejected until more tokens become available.

**4. Leaky Bucket**

Requests enter a queue and are processed at a controlled rate.

This helps manage sudden increases in traffic and maintain a more consistent request-processing rate.

## Rate Limiting Example Using Python

The following example demonstrates a simple rate limiter using Python's built-in modules.

```python
import time

requests = {}

LIMIT = 5
TIME_WINDOW = 60


def rate_limit(user):

    current_time = time.time()

    if user not in requests:
        requests[user] = []

    requests[user] = [
        request_time
        for request_time in requests[user]
        if current_time - request_time < TIME_WINDOW
    ]

    if len(requests[user]) >= LIMIT:
        return "Rate limit exceeded. Try again later."

    requests[user].append(current_time)

    return "Request accepted."


for i in range(7):
    print(rate_limit("user_1"))
```

In this example:

- Each user is tracked separately.
- The application allows five requests within 60 seconds.
- Older request timestamps are removed from the tracking list.
- Additional requests are rejected once the limit is reached.

This is a basic demonstration. Production applications generally use dedicated rate-limiting libraries or shared storage such as Redis, especially when running multiple backend instances.

## Tools Used for Rate Limiting

Some commonly used tools and technologies include:

- **Redis:** Stores request counters and timestamps for distributed rate limiting.
- **FastAPI:** Supports rate limiting through third-party packages.
- **NGINX:** Can limit incoming HTTP requests at the server level.
- **Cloudflare:** Provides API protection and rate-limiting capabilities.
- **Amazon API Gateway:** Provides built-in API throttling and usage controls.

## Rate Limiting vs Throttling

These two concepts are related but have different purposes.

| Rate Limiting | Throttling |
|---|---|
| Defines how many requests are allowed within a period. | Controls or slows down request processing. |
| Excess requests may be rejected. | Excess traffic may be delayed or restricted. |
| Focuses on enforcing usage limits. | Focuses on controlling traffic flow. |

## Best Practices

- Set reasonable request limits based on application requirements.
- Apply stricter limits to sensitive endpoints such as login and password reset.
- Identify clients using appropriate identifiers, such as API keys or user IDs.
- Return HTTP 429 when requests exceed the allowed limit.
- Include retry information where appropriate.
- Use shared storage such as Redis when rate limiting across multiple backend instances.
- Monitor request patterns to identify unusual traffic.

## Conclusion

API rate limiting is an important technique for controlling API usage and protecting backend infrastructure.

It prevents clients from sending excessive requests, reduces unnecessary server workload and helps maintain application availability.

It is commonly implemented using request counters, time windows and technologies such as Redis, NGINX and API gateways.

## References

- [MDN – HTTP 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)
- [Redis Documentation](https://redis.io/docs/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [Amazon API Gateway – Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)