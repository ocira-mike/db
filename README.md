# Tbug-Enhanced Db Class

A modified version of the original **Trongate Framework** `Db` class that automatically logs database queries to Tbug for debugging, monitoring, and performance analysis.

This enhancement preserves the original functionality of Trongate's database layer while adding automatic query tracking, execution timing, parameter inspection, and query diagnostics during development.

> **Note:** This project builds upon the original Trongate `Db` class and is intended as a development-focused enhancement. All core database functionality remains the work of the Trongate team.

---

## Overview

The Tbug-Enhanced Db Class extends the standard Trongate database layer by automatically logging every database query to Tbug.

Without changing existing application code, developers gain visibility into:

* Executed SQL statements
* Query execution times
* Bound parameters
* Stack traces
* Calling locations
* Slow queries
* Query statistics

The goal is to make debugging and performance analysis effortless during development.

---

## Features

### Automatic Query Logging

Every supported database operation is automatically recorded by Tbug.

| Method            | Query Logged | Duration Logged | Parameters Logged |
| ----------------- | ------------ | --------------- | ----------------- |
| `insert()`        | ✅            | ✅               | ✅                 |
| `update()`        | ✅            | ✅               | ✅                 |
| `delete()`        | ✅            | ✅               | ✅                 |
| `query()`         | ✅            | ✅               | ❌                 |
| `query_bind()`    | ✅            | ✅               | ✅                 |
| `count()`         | ✅            | ✅               | ❌                 |
| `get()`           | ✅            | ✅               | ❌                 |
| `get_where()`     | ✅            | ✅               | ❌                 |
| `get_one_where()` | ✅            | ✅               | ❌                 |
| `get_where_in()`  | ✅            | ✅               | ✅                 |
| `insert_batch()`  | ✅            | ✅               | ✅                 |

---

## What Gets Logged

Every query entry includes:

### SQL Query

The exact SQL statement executed by the database layer.

### Execution Time

Measured with microsecond precision using:

```php
microtime(true)
```

### Query Parameters

Prepared statement values and bound parameters are recorded for inspection.

### Call Location

The source file and line number where the query originated.

### Stack Trace

A complete method call hierarchy showing how the query was triggered.

### Status Information

* Success
* Error
* Execution metadata

---

## How It Works

### Example: Insert Method

```php
public function insert(array $data, string $table): int {

    $start = microtime(true);

    // Execute insert query...

    $duration = microtime(true) - $start;

    $this->logToTbug($sql, $duration, $data);

    return (int) $this->dbh->lastInsertId();
}
```

---

### Query Logging Method

```php
private function logToTbug(
    string $sql,
    float $duration,
    array $params = []
): void {

    if (
        class_exists('Tbug') &&
        method_exists('Tbug', 'logQuery')
    ) {
        Tbug::logQuery(
            $sql,
            $duration,
            $params,
            'success'
        );
    }
}
```

The logging mechanism is lightweight and executes automatically after each query.

---

## Benefits

### Zero-Effort Debugging

No manual logging calls are required.

```php
Tbug::logQuery(...);
```

All database activity is captured automatically.

---

### Performance Visibility

Quickly identify:

* Slow queries
* Query bottlenecks
* Excessive database usage
* Performance regressions

---

### Slow Query Detection

Queries exceeding the configured threshold (100ms by default) are automatically highlighted.

---

### Full Stack Traces

See exactly:

* Which controller executed the query
* Which model triggered it
* Which service or library called it

---

### Parameter Inspection

Prepared statement values are visible directly inside Tbug.

---

### Drop-In Replacement

Existing applications require no code changes.

Simply replace the Db class file.

---

## Usage

Instantiate the database class normally.

```php
$db = new Db();

$db = new Db('users');

$db = new Db(null, 'analytics');
```

Logging happens automatically.

### Insert Example

```php
$db->insert([
    'name' => 'John',
    'email' => 'john@example.com'
], 'users');
```

### Standard Query

```php
$db->query(
    'SELECT * FROM users',
    'array'
);
```

### Prepared Query

```php
$db->query_bind(
    'SELECT * FROM users WHERE id = :id',
    ['id' => 5]
);
```

No additional configuration is required.

---

## Viewing Queries in Tbug

Open the **Database** tab within the Tbug debug panel.

Available information includes:

* Executed SQL queries
* Query execution time
* Bound parameters
* Slow query indicators
* Stack traces
* Total query count
* Total execution time
* Average query duration

---

## Development Workflow

### Development Environment

Recommended usage:

* Debugging SQL issues
* Monitoring application performance
* Investigating database bottlenecks
* Reviewing query behavior

### Production Environment

For maximum performance:

1. Replace the enhanced Db class with the standard Trongate Db class.
2. Remove logging overhead entirely.
3. Continue using the same application code.

No application changes are required.

---

## Advantages

* Automatic query logging
* No manual instrumentation
* Performance monitoring
* Slow query detection
* Stack trace visibility
* Parameter inspection
* Minimal integration effort
* Drop-in replacement
* Compatible with existing Trongate applications

---

## Credits & Attribution

This project is based on the original `Db` class provided by the Trongate Framework.

The core database layer, architecture, and implementation remain the work of the Trongate team. This enhancement simply adds automatic Tbug query logging and performance monitoring while preserving compatibility with the original framework.

Special thanks to:

* David Adams, creator of the Trongate Framework
* The Trongate development team
* The Trongate community and contributors

### Original Framework

For framework documentation, updates, and official resources:

https://trongate.io

### Enhancement Notice

The Tbug-Enhanced Db Class is an independent enhancement and is not an official Trongate component unless otherwise stated. It is intended to assist developers during debugging and performance analysis while maintaining compatibility with the original framework.

---

## Summary

The Tbug-Enhanced Db Class provides complete database visibility with virtually zero developer effort.

Every query is automatically:

* Captured
* Timed
* Logged
* Analyzed

This allows developers to debug issues faster, identify performance bottlenecks, and gain a deeper understanding of application behavior while retaining full compatibility with the original Trongate database layer.
