# Race Conditions

## Introduction

A race condition occurs when multiple operations access or modify the same data at the same time, and the final result depends on the order in which those operations are executed.

This is a common problem in backend applications where multiple users can perform actions simultaneously.

For example, imagine an online store has only one item left in stock. Two customers try to purchase that item at almost the same time.

If the backend does not handle these requests properly, both customers might successfully place an order even though only one item is available.

This is known as a race condition.

## How Race Conditions Occur

Consider a product with the following stock:

```text
Available Stock = 1
```

Two customers send purchase requests at nearly the same time.

The backend performs these operations:

1. Customer A checks the available stock.
2. Customer B checks the available stock.
3. Both requests receive the value `1`.
4. Customer A completes the purchase.
5. Customer B also completes the purchase.

The result is that two orders are created for one available item.

The problem occurs because both requests read the same stock value before either request updates it.

## A Simple Example

Consider this Python code:

```python
stock = 1

def purchase():
    global stock

    if stock > 0:
        stock -= 1
        print("Purchase successful")
    else:
        print("Out of stock")
```

This example works for simple sequential execution.

However, if multiple threads or processes execute the operation simultaneously, both might check the stock before either updates it.

This can result in incorrect stock values or duplicate purchases.

## Common Causes of Race Conditions

### 1. Multiple Requests

A backend server may receive hundreds of requests simultaneously. If several requests modify the same resource, they can interfere with one another.

### 2. Shared Data

When multiple threads or processes access the same data, an operation may be interrupted before it finishes.

### 3. Database Updates

Two transactions may read and update the same database record at the same time, causing one update to overwrite another.

### 4. Distributed Applications

In applications running across multiple servers, requests may reach different backend instances that are trying to modify the same data.

## How to Prevent Race Conditions

### 1. Database Transactions

Transactions allow a group of database operations to be executed as a single logical unit.

For example, checking stock and reducing the quantity should happen within one transaction.

### 2. Row-Level Locking

Databases such as PostgreSQL support row-level locking.

A transaction can lock a particular row so another transaction cannot modify it until the lock is released.

Example:

```sql
BEGIN;

SELECT stock
FROM products
WHERE id = 1
FOR UPDATE;

UPDATE products
SET stock = stock - 1
WHERE id = 1 AND stock > 0;

COMMIT;
```

The row lock helps prevent two transactions from modifying the same product stock simultaneously.

In a real application, the backend must also check whether the update affected a row before confirming the purchase.

### 3. Atomic Operations

An atomic operation is completed as one indivisible operation.

For example:

```sql
UPDATE products
SET stock = stock - 1
WHERE id = 1 AND stock > 0;
```

The database performs the stock check and update together. The application should check the number of affected rows to determine whether the purchase can proceed.

### 4. Optimistic Locking

Optimistic locking uses a version number to detect whether another transaction has changed a record.

If the version has changed before an update is completed, the application can reject or retry the operation.

## Where Race Conditions Matter

Race conditions are especially important in:

- Online shopping and inventory systems.
- Banking and payment applications.
- Ticket booking platforms.
- User account updates.
- Reservation systems.
- Applications with multiple backend instances.

## Important Points

- Race conditions are not limited to multithreading.
- Multiple database transactions can also create race conditions.
- Simply checking a value before updating it is not always safe.
- Database-level protection is important for critical operations.
- Proper transaction handling helps maintain data consistency.

## Conclusion

Race conditions can cause incorrect data, duplicate operations, and unexpected application behaviour. Backend developers must handle concurrent requests carefully using database transactions, locking, and atomic operations.