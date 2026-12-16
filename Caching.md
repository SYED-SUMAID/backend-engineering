# Caching

## Introduction

Caching is a technique used in backend development to improve application performance by temporarily storing frequently accessed data.

Instead of requesting the same information from the database every time, an application can retrieve it from a cache when available.

A cache stores data in a location that can be accessed faster than the original data source. This reduces repeated database queries, improves response times and helps applications handle more requests efficiently.

For example, consider an e-commerce website where thousands of users frequently access the same product information. Instead of fetching product details from the database for every request, the application can store frequently accessed products in a cache and retrieve them directly when needed.

## How Does Caching Work?

Caching generally follows a simple process:

1. A client sends a request to the backend.
2. The backend checks whether the requested data exists in the cache.
3. If the data is available, the application returns it directly from the cache.
4. If the data is not available, the backend fetches it from the database.
5. The retrieved data is stored in the cache for future requests.
6. The backend sends the response to the client.

This process reduces the need to repeatedly access the database.

### Cache Flow

```text
          CLIENT
             |
             v
          BACKEND
             |
             v
        CHECK CACHE
             |
        +----+----+
        |         |
      FOUND     NOT FOUND
        |         |
        v         v
    RETURN     DATABASE
     DATA         |
        |         v
        |      STORE IN
        |       CACHE
        |         |
        +----+----+
             |
             v
          CLIENT
```

## What Is a Cache Hit and Cache Miss?

Two important terms used in caching are:

**Cache Hit**

A cache hit occurs when the requested data is already available in the cache.

The application retrieves the data directly without querying the original database.

**Cache Miss**

A cache miss occurs when the requested data is not available in the cache.

The application then retrieves the data from the database and may store it in the cache for future requests.

## Types of Caching

Caching can be implemented at different levels of an application.

**1. Browser Caching**

Browsers temporarily store resources such as images, CSS files and JavaScript files.

This reduces repeated downloads when users revisit a website.

**2. Server-Side Caching**

The backend stores frequently requested data so that it does not need to repeatedly fetch the same information from the database.

**3. Database Caching**

Frequently accessed database results may be stored in memory to reduce repeated database operations.

**4. CDN Caching**

A Content Delivery Network (CDN) stores copies of website resources on servers distributed across different locations.

This allows users to access content from a nearby server instead of always requesting it from the original server.

## Popular Caching Tools

Some commonly used caching technologies include:

- **Redis:** An in-memory data store commonly used for caching, session management and fast data access.
- **Memcached:** A distributed memory caching system used to store frequently accessed data.
- **Varnish:** An HTTP reverse proxy cache used to speed up web applications.
- **Cloudflare CDN:** Caches website content across a distributed network of servers.

## How Does Caching Improve Backend Performance?

Caching improves backend performance in several ways.

**1. Faster Response Time**

Data can be retrieved from memory instead of performing repeated database queries. This helps reduce the time required to respond to requests.

**2. Reduced Database Load**

Frequently requested information can be served from the cache, reducing the number of queries sent to the database.

**3. Better Scalability**

By reducing repeated database operations, the backend can handle more incoming requests without putting unnecessary pressure on the database.

**4. Improved User Experience**

Faster responses help websites and applications feel more responsive, especially when users frequently access the same information.

**5. Reduced Infrastructure Costs**

Lower database workload can reduce the computing resources required to handle application traffic.

## Cache Expiration (TTL)

Cached data should not always remain stored permanently.

Time To Live (TTL) defines how long data remains in the cache before it expires.

For example, if a product's information is cached with a TTL of 300 seconds, the cached entry expires after five minutes.

After expiration, the application can fetch fresh information from the database and cache it again.

TTL helps prevent cached information from remaining outdated for too long.

## Cache Invalidation

Cache invalidation is the process of removing or updating cached data when the original information changes.

For example, if an online store updates the price of a product, the old cached price should not continue to appear.

The application can remove the outdated cache entry or update it with the latest information.

Keeping cached data consistent with the original database is an important part of caching.

## Simple Caching Example Using Python

The following example demonstrates basic caching using Python's built-in dictionary.

```python
cache = {}

def get_user(user_id):

    if user_id in cache:
        print("Fetching data from cache")
        return cache[user_id]

    print("Fetching data from database")

    user = {
        "id": user_id,
        "name": "Ahmed"
    }

    cache[user_id] = user

    return user


print(get_user(1))
print(get_user(1))
```

**Output:**

```text
Fetching data from database
{'id': 1, 'name': 'Ahmed'}

Fetching data from cache
{'id': 1, 'name': 'Ahmed'}
```

In the first request, the user information is fetched and stored in the cache.

In the second request, the same information is retrieved directly from the cache instead of fetching it again.

This is a basic demonstration of how caching works.

## Challenges of Caching

Although caching improves performance, it also introduces some challenges.

- **Stale Data:** Cached information may become outdated when the original data changes.
- **Cache Invalidation:** Developers must decide when outdated information should be removed or updated.
- **Memory Usage:** Storing large amounts of cached data requires additional memory.
- **Cache Misses:** When requested data is unavailable, the application must still access the original data source.
- **Cache Consistency:** Keeping cached information synchronized with the database can be difficult in distributed applications.

## Conclusion

Caching is an important technique in backend engineering that helps improve application performance and reduce database workload.

By temporarily storing frequently accessed information, applications can respond to requests faster and handle higher traffic more efficiently.

Tools such as Redis and Memcached are commonly used to implement caching in modern backend systems.

Caching does not replace a database. Instead, it works alongside the database to make data retrieval more efficient.

## References

- [Redis Documentation](https://redis.io/docs/)
- [Memcached Documentation](https://memcached.org/)
- [Cloudflare – What Is Caching?](https://www.cloudflare.com/learning/cdn/what-is-caching/)