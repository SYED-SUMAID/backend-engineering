# Pagination

## Introduction

Pagination is a technique used to divide large amounts of data into smaller parts called pages.

Instead of returning thousands of records in a single API response, the backend sends a limited number of records at a time.

For example, an API containing 1,000 blog posts might return only 10 posts per request.

## Why Pagination Is Important

- **Better performance:** The server processes and returns fewer records at a time.
- **Faster responses:** Smaller responses generally take less time to transfer.
- **Lower memory usage:** Applications do not need to load the entire dataset at once.
- **Better user experience:** Users can navigate through results more easily.
- **Scalability:** APIs can handle larger datasets more efficiently.

## How It Works

Suppose an API contains 100 users and returns 10 users per page.

The client can request:

```text
/api/users?page=1&limit=10
```

This returns the first 10 users.

The next request:

```text
/api/users?page=2&limit=10
```

Returns the next 10 users.

The client can continue requesting pages until all records have been retrieved.

## Common Pagination Methods

### 1. Offset-Based Pagination

This method uses an offset to determine how many records should be skipped.

Example:

```text
/api/products?offset=0&limit=10
```

Returns the first 10 products.

```text
/api/products?offset=10&limit=10
```

Skips the first 10 products and returns the next 10.

**Advantages:**
- Easy to implement.
- Simple to understand.
- Useful for smaller datasets.

**Limitation:**

Large offsets can become slower because the database may need to scan and skip many records. Results can also shift when records are added or removed.

### 2. Cursor-Based Pagination

This method uses a cursor to identify where the next set of records should begin.

Example:

```text
/api/products?limit=10
```

The response may include:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Laptop"
    },
    {
      "id": 2,
      "name": "Keyboard"
    }
  ],
  "next_cursor": "product_2"
}
```

The client uses the returned cursor to request the next set:

```text
/api/products?limit=10&cursor=product_2
```

**Advantages:**
- Works well with large datasets.
- Avoids large offset calculations.
- More stable when new records are added, provided the cursor uses a suitable ordering field.

## Example API Response

A paginated API may return data along with pagination information.

```json
{
  "data": [
    {
      "id": 1,
      "name": "John"
    },
    {
      "id": 2,
      "name": "Sarah"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total_records": 100,
    "total_pages": 10
  }
}
```

This helps the frontend understand how many records are available and which page is currently displayed.

## Best Practices

- Set a reasonable default page size.
- Set a maximum limit to prevent very large responses.
- Use consistent sorting so records appear in a predictable order.
- Use cursor-based pagination for large or frequently changing datasets when appropriate.
- Return useful pagination information.
- Validate page numbers, limits, and cursors.

## Conclusion

Pagination makes APIs more efficient by returning data in smaller, manageable sections. It improves response handling and helps applications work with large datasets without loading everything at once.